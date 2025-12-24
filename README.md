# Surface Laptop Go (1st Gen) — Bought It, Now What?

This repository is not a buying guide — it’s a **practical survival guide** for owners who already have this device and want to turn it into something usable.

---

## Why This Matters

At its typical retail price, there were — and still are — laptops that offer:

- More RAM
- Faster storage
- Better Linux support (surface's linux support is not much good...)
- Better performance overall

If you’re evaluating options *before* purchase, this device is hard to wholeheartedly recommend at its price point.

This guide is instead for people who:

✅ Already own the device  
✅ Want to squeeze as much real-world usability from it as possible  
✅ Are willing to try different OS options to improve experience

---

## Windows — The Default, but Underpowered Here

> ❌ **Not recommended on the 4GB / 64GB model**

Windows is the only officially supported OS, but on this config:

- 4GB of RAM is constantly under pressure
- The 64GB eMMC fills quickly and performs slowly
- Background system activity further degrades responsiveness

### Bottom Line

Windows *runs*, but only for very **light tasks** (single browser tab, simple text editing).  
At this price point, better Windows experiences exist elsewhere.

---

## Linux (Fedora) ⚠️ — Fragile and Firmware-Sensitive

> ⚠️ **Boot issues still exist**

Fedora can run on Surface hardware, but **boot reliability is a real problem** due to firmware / UEFI / kernel interactions.

### Status
- Fedora 42 → ❌ issue reproduced
- Fedora 43 → ❓ not tested
- Live ISO direct boot → ❌ often fails
- Ventoy workaround → ⚠️ sometimes works
- linux-surface kernel → ⚠️ workaround, not a fix

This is **not simply a Fedora version issue**.  
It is an upstream problem involving Surface firmware (NX mode), GRUB, and the Linux kernel.

### Verdict
Possible, but fragile.  
Only recommended if you are comfortable debugging boot issues and managing custom kernels.

---

## Linux (Other Distros) — ✅ Recommended

> ✅ **Best general-purpose choice**

Most non-Fedora Linux distributions behave better:

- Ubuntu / Ubuntu-based distros
- Debian
- Arch Linux

### Ubuntu & Similar
- Easiest setup
- Stable behavior
- Reasonable power management

### Arch Linux (Advanced Users)
- Requires more expertise
- Can achieve **better performance**
- Lower background overhead
- More control over thermals and services

> If you know what you’re doing, Arch can squeeze noticeably more responsiveness out of this hardware.

### Verdict
**Linux is strongly recommended**,  
with Ubuntu for most users and Arch for advanced users chasing performance.

---

## ChromeOS (Brunch Framework) — ✅ Best Overall Experience (with Caveats)

> ✅ **Most usable OS overall**

ChromeOS via **Brunch Framework** offers the best balance for low-end hardware.

### Important: Image Selection

Because the Surface Laptop Go uses **Ice Lake**,  
you **must use the `voxel` image** when installing Brunch.

> Even though "voxel" usually expects 11th gen+,  
> Ice Lake works correctly with the Voxel image.

### Pros
- Smooth UI even on 4GB
- Minimal background load
- Good battery life

### Performance & Thermals

#### Crostini (Linux container)
- Fan spins up aggressively
- Sustained high CPU usage
- Not pleasant for long-running tasks

> Crostini works, but stresses the system too much.

#### ARCVM (Android via Brunch)
- Fan may spin up briefly at launch
- Tends to calm down after some time
- Appears lighter than Crostini

> ⚠️ Limited testing — not fully verified.

### Verdict
ChromeOS (Brunch + Voxel) is the **most balanced option**,  
as long as you avoid heavy Linux workloads.

---

## ChromeOS Flex — ⚠️ Incomplete Surface Support

> ⚠️ **Performance is fine, integration is not**

ChromeOS Flex itself performs reasonably well:

- UI responsiveness is good
- Low memory usage
- General browsing experience is smooth

However, on Surface hardware:

- Surface-specific support is lacking
- Battery indicator and other hardware features may be missing
- Overall system integration feels incomplete

### Verdict
ChromeOS Flex is **not slow**, but **not well-supported** on Surface devices.

---

## FydeOS (for You / for PC) — ⚠️ Paid or Incomplete, Depending on Edition

> ⚠️ **Two editions, neither ideal here**

### FydeOS for You
- **Paid subscription-based OS**
- Includes OTA updates and official support
- Supports **Android applications**
- May boot and run on Surface devices

However:
- Requires ongoing payment
- Does not fundamentally solve Surface firmware or hardware quirks
- Hard to justify paying on already constrained hardware

### FydeOS for PC
- Free edition
- Also supports **Android applications**
- Lacks Surface-specific optimizations

As a result:
- Suffers from **the same kind of issues as ChromeOS Flex**
  - Incomplete hardware integration
  - Missing Surface-specific features (e.g. battery reporting)

### Verdict
- FydeOS offers Android app support, which is a clear advantage
- However:
  - **for You** → paid, questionable value
  - **for PC** → free, but Flex-like integration problems

Neither edition clearly beats **Brunch ChromeOS** on this device.

---

## At This Price Point — What Else Was There?

**Important reality check:**

At ~$549, there were other laptops available that offered:

- **8GB of RAM**
- **NVMe SSD storage**
- **Better Linux or Windows performance**
- **Longer usable life before upgrade pressure**

This guide does *not* gloss over that.  
If you’re here, it’s because you already bought the Surface Laptop Go — so let’s focus on what works.

---

## Final Recommendation

| OS | Verdict |
|----|--------|
| Windows | ❌ Too heavy |
| Fedora | ⚠️ Known issues |
| Other Linux (Ubuntu, etc.) | ✅ Recommended |
| Arch Linux | ✅ Best performance (advanced users) |
| ChromeOS (Brunch + Voxel) | ✅ Best overall |
| ChromeOS Flex | ⚠️ Incomplete |
| FydeOS for You | ⚠️ Paid |
| FydeOS for PC | ⚠️ Flex-like issues ||

---
## Closing Thoughts

This device was never a great value —  
especially at **$549**.

This guide exists solely to help those who already own it:

- Linux (Ubuntu / Arch) if you want control
- ChromeOS (Brunch + Voxel) if you want usability
- Avoid Windows on low-end configs

If you’re buying today:  
**look elsewhere**.
