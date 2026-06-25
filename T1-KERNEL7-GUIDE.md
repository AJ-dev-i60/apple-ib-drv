# Apple T1 Touch Bar on Linux kernel 7.x (MacBookPro14,3 and other T1 Macs)

Getting the **T1 Touch Bar** (function/control strip + keys) working on **Linux kernel 7.x**
by forward-porting the out-of-tree `apple-ib-drv` driver, with the **module-load hard-lock**
(the thing that freezes the whole machine) fixed.

> **Scope / what works:** the Touch Bar **lights up** (control strip; hold **Fn** for F1–F12)
> and its **keys register** (Esc, F-keys, brightness/volume). It **auto-loads at boot** and
> **survives kernel upgrades** (DKMS). Verified on **MacBookPro14,3** (2017 15", Intel
> i7-7820HQ, T1/iBridge), **Ubuntu, kernel 7.0.0-14 and 7.0.0-22**.
>
> **Not covered:** custom per-pixel rendering on the bar (the T1 renders the *built-in*
> function/control strip itself once told the mode — that's all that's needed for F-keys;
> arbitrary custom graphics would require reverse-engineering the T1 display protocol and is
> out of scope here).

---

## Background: why the T1 Touch Bar is dark on modern kernels

- The T1 ("iBridge") exposes itself as a composite USB device **`05ac:8600`**. The Touch Bar,
  ambient-light sensor (ALS), and FaceTime camera all live behind it. (This is distinct from
  `applespi`, the SPI driver for the internal keyboard/trackpad.)
- The **in-tree** T2 Touch Bar drivers (`hid-appletb-kbd` = 8302, `hid-appletb-bl` = 8102,
  `appletbdrm`) **reject the T1** (`8600`, `-ENODEV`). There is **no mainline path** for the T1
  — the out-of-tree [`apple-ib-drv`](https://github.com/t2linux/apple-ib-drv) is the only option.
- Since **Linux 6.3**, commit **`e04955db` ("HID: Recognize sensors with application
  collections")** tags the iBridge's ALS (a top-level *application* collection) as
  `HID_GROUP_SENSOR_HUB`, so **`hid-sensor-hub` claims the device** and the Touch Bar driver
  can't bind. Tracked upstream in **[t2linux/kernel#12](https://github.com/t2linux/kernel/issues/12)**
  (still open; the only workaround discussed there is reverting the commit / pinning an old
  kernel). This guide does **not** revert anything — it ports the driver forward instead.

The base driver (`apple-ibridge` + `apple-touchbar`) last built cleanly around kernel ~6.1.
On 7.x it **compiles unchanged** but **loading it hard-freezes the machine** — which is the
real blocker this guide solves.

---

## The fixes

Apply these to the **t2linux** fork of `apple-ib-drv`
(`git clone https://github.com/t2linux/apple-ib-drv`; this guide is against
commit `4afd309`, which renamed `apple-ib-tb.c` → `apple-touchbar.c`).

### Fix 1 — The hard-lock: skip the `ASOC.SOCW(1)` ACPI power-on  ⭐ (the key finding)

**Symptom:** `insmod apple-ibridge.ko` **hard-locks the entire machine** (black screen, IRQs
off, nothing flushed to disk, no oops). On the *next* boot the box may then wedge in an
`applespi` ENOMEM/ZONE_DMA storm (`Error reading from device: -12`) — a near soft-brick.

**Root cause:** at module load the platform/ACPI probe `appleib_alloc_device()` calls
`acpi_execute_simple_method(ASOC.SOCW, 1)` **unconditionally**, with **no timeout**, to power
on the iBridge. On the T1 this vendor AML traps to the Apple EC and **never returns** → hard
lockup. (The ACPI device is `APP7777:00` at `\_SB_.PCI0.XHC1.RHUB.ASOC`.) The two *other*
SOCW calls in the driver are suspend/resume-only and are not the trigger. Notably, the T1
**does not actually need** this power-on at module-load time to function.

**Fix:** add a module parameter to skip that one call (the ACPI handle is still fetched, so
suspend/resume paths are unaffected):

```c
/* near the top of apple-ibridge.c, after the config #defines */
static bool skip_acpi_power;
module_param(skip_acpi_power, bool, 0444);
MODULE_PARM_DESC(skip_acpi_power,
    "Skip ASOC.SOCW(1) iBridge power-on AML at probe (T1 hard-lock workaround)");
```

```c
/* in appleib_alloc_device(), gate the existing call: */
if (!skip_acpi_power) {
    sts = acpi_execute_simple_method(ib_dev->asoc_socw, NULL, 1);
    if (ACPI_FAILURE(sts))
        dev_warn(&pdev->dev, "SOCW(1) failed: %s\n", acpi_format_exception(sts));
} else {
    dev_warn(&pdev->dev, "skip_acpi_power=1: NOT running ASOC.SOCW(1) power-on\n");
}
```

Then load with `skip_acpi_power=1`. **This single change is what makes the T1 module load
without freezing.** With it skipped, the HID probe path (`hid_hw_start`/`hid_hw_open`) runs
fine — confirming SOCW(1) was the *sole* cause of the lockup.

### Fix 2 — UBSAN out-of-bounds in `appleib_add_device`

After Fix 1, loading triggers a UBSAN warning: *"index -1 is out of range for type
`hid_device *[2]`"*. The code indexed `sub_hdevs[]` by **HID collection index**; on a failed
lookup that's `-1`, underflowing the array.

**Fix:** index by **slot** (`dev_id - appleib_sub_hid_ids`, i.e. 0..1), skip an already-used
slot, and return `ERR_CAST(...)` instead of writing to `sub_hdevs[-1]`.

### Fix 3 — `appleib_ll_parse` no-op → restore `hid_parse_report` (fixes `-ENODEV`)

The sub-device fails to register: `hid_add_device` returns `-ENODEV` at
`if (!hdev->dev_rdesc)`. t2linux's `appleib_ll_parse` is a no-op `return 0;` (its comment
"we've already called hid_parse_report()" is false on 7.x), so `dev_rdesc` stays NULL.

**Fix:** parse the parent's report descriptor (matches the older `Redecorating` reference impl):

```c
return hid_parse_report(hdev, hdev_info->hdev->rdesc, hdev_info->hdev->rsize);
```

### Fix 4 — T1 activation: light the bar with the mode interface alone

After binding, the bar still stays **dark**. `appletb_test_and_mark_active()` requires **both**
`mode_iface.hdev` **and** `disp_iface.hdev`, but the **T1 only has the mode interface** — so it
never becomes "active", never sends the mode-set, and the bar never lights.

**Fix (in `apple-touchbar.c`):**
1. `appletb_test_and_mark_active` and `_inactive`: allow the **`is_t1`** path to
   activate/deactivate on **`mode_iface` alone** (no `disp_iface`).
2. `appletb_set_tb_disp`: make it a **no-op returning 0 for `is_t1`** (the T1 has no separate
   display interface; the mode-set drives the bar). This kills the `-ENOTCONN` / NULL
   `disp_field` paths.

The driver then sends `MODE=FN/SPCL` on probe and **the T1 renders the function/control strip
itself** — no display-protocol reverse-engineering needed for F-keys. (Manual proof, if you
want to test the panel before the driver fix: a vendor `SET_REPORT`
`bmRequestType=0x41 bRequest=0x09 wValue=0x0202 wIndex=2 data=[mode]`, modes ESC=0 FN=1 SPCL=2
OFF=3, lights the bar directly via usbdevfs.)

### Fix 5 — NULL-guard the sparse `sub_hdevs[]` (crash on USB autosuspend)

Once Fix 2 makes `sub_hdevs[]` **sparse** (only populated slots set, others NULL), the shared
iteration helper `appleib_forward_int_op()` dereferences `sub_hdev->driver` without a NULL check
→ a **page-fault Oops** the moment the iBridge hits USB autosuspend, even while the machine is
idle. (The suspend handler forwards its op through this same helper, so this is the path that
crashes.)

**Fix:** NULL-guard the slot in `appleib_forward_int_op`:

```c
sub_hdev = hdev_info->sub_hdevs[i];
if (sub_hdev && sub_hdev->driver) {   /* was: if (sub_hdev->driver) */
    ...
}
```

(Also disable iBridge USB autosuspend via udev — see persistence below — to avoid the edge case
entirely.)

---

## Build

```bash
sudo apt install -y build-essential linux-headers-$(uname -r)   # or your distro's equivalent
git clone https://github.com/t2linux/apple-ib-drv
cd apple-ib-drv
# apply the 5 fixes above to apple-ibridge.c / apple-touchbar.c
make
# -> apple-ibridge.ko, apple-touchbar.ko (vermagic must match `uname -r`)
```

**First load (test, current boot only):**
```bash
sync
sudo insmod ./apple-ibridge.ko skip_acpi_power=1   # MUST pass skip_acpi_power=1
# apple-touchbar auto-loads via the HID alias hid:b0003g*v00001D6Bp00000301
dmesg | tail -30      # want: "NOT running ASOC.SOCW(1) power-on", sub-dev 1d6b:0301, no UBSAN/Oops
```
The bar should light (Fn → F1–F12) and keys should register.

> ⚠️ **Always pass `skip_acpi_power=1`.** A plain load runs SOCW(1) and **hard-freezes the box**.
> Keep an **external USB keyboard** attached for any testing — the only Esc/F-keys are on the
> (initially dead) bar.

---

## Make it permanent (DKMS + auto-load)

DKMS rebuilds the module automatically on kernel upgrades (without it, a kernel bump silently
kills the Touch Bar — the `.ko` is vermagic-locked to one kernel).

**1. DKMS package** — copy the patched source to `/usr/src/apple-ib-drv-0.1/` and add
`dkms.conf`:
```
PACKAGE_NAME="apple-ib-drv"
PACKAGE_VERSION="0.1"
BUILT_MODULE_NAME[0]="apple-ibridge"   DEST_MODULE_LOCATION[0]="/updates"
BUILT_MODULE_NAME[1]="apple-touchbar"  DEST_MODULE_LOCATION[1]="/updates"
MAKE[0]="make KVERSION=${kernelver}"
CLEAN="make clean"
AUTOINSTALL="yes"
```
```bash
sudo dkms add    -m apple-ib-drv -v 0.1
sudo dkms build  -m apple-ib-drv -v 0.1
sudo dkms install -m apple-ib-drv -v 0.1
dkms status      # apple-ib-drv/0.1, <kernel>: installed
```

**2. Pass the critical parameter at boot** — `/etc/modprobe.d/apple-touchbar.conf`:
```
options apple_ibridge skip_acpi_power=1
```
**Without this line the boot-time auto-load runs SOCW(1) and hard-freezes the boot.**

**3. Force-load at boot** — `/etc/modules-load.d/apple-touchbar.conf`:
```
apple-ibridge
```
(`apple-touchbar` then auto-loads via its HID alias.)

**4. Disable iBridge USB autosuspend** — `/etc/udev/rules.d/99-ibridge-touchbar.rules`:
```
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="05ac", ATTR{idProduct}=="8600", TEST=="power/control", ATTR{power/control}="on"
```

Optional: always-F-keys instead of the control strip → add `options apple_touchbar fnmode=2`
(or set via the driver's `fnmode` parameter; default is the control strip with Fn for F-keys).

---

## Recovery (if a boot ever misbehaves)

The modules load **post-boot** (not from initramfs), so risk is low, but if needed:
- At the GRUB menu press **`e`**, append to the `linux` line:
  `modprobe.blacklist=apple_ibridge,apple_touchbar`, then boot and investigate.
- A **cold power-off / SMC reset** (hold Left Ctrl+Opt+Shift+Power ~10s) clears any wedged
  T1/EC SPI state.

---

## Status / limitations

- ✅ Function/control strip lights; Fn → F1–F12; bar keys register; auto-loads; survives reboot
  and kernel upgrades (DKMS).
- The **ALS** interface is left to `hid-sensor-hub` (the `e04955db` squatter) — not force-unbound;
  harmless for Touch Bar use.
- **No custom rendering** (M4): the T1 draws the built-in strip itself; arbitrary graphics would
  need the (un-reverse-engineered) T1 display protocol.

## Credits / prior art
- [t2linux/apple-ib-drv](https://github.com/t2linux/apple-ib-drv) — the base driver this ports forward.
- [t2linux/kernel#12](https://github.com/t2linux/kernel/issues/12) — the open bug this addresses.
- [F13-Kr1pt0n/macbook-pro-touchbar-driver](https://github.com/F13-Kr1pt0n/macbook-pro-touchbar-driver)
  — parallel MacBookPro14,3 fork targeting kernel 6.15+.
- [Redecorating/apple-ib-drv](https://github.com/Redecorating/apple-ib-drv) — older layout, correct `ll_parse` reference.
- [roadrunner2 gist](https://gist.github.com/roadrunner2/1289542a748d9a104e7baec6a92f9cd7),
  [Dunedan/mbp-2016-linux](https://github.com/Dunedan/mbp-2016-linux) — general 2016/2017 MBP Linux state.
</content>
