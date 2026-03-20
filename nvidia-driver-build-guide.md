# Building NVIDIA Proprietary Driver on Bleeding-Edge Linux Kernels — Complete Guide

**System:** Linux From Scratch, GTX 1660 Super (TU116), kernel 7.0-rc3, LGA 775 (EP43T-UD3L)
**Driver:** NVIDIA 590.48.01
**Date:** 2026-03-20

This documents every issue encountered installing the NVIDIA proprietary driver on a bleeding-edge kernel, and how each was resolved. The journey involved 5+ failed attempts across 3 driver versions before success.

---

## Hardware Context

- **GPU:** ASUS TUF GTX 1660 Super 6GB (Turing TU116)
- **Board:** Gigabyte EP43T-UD3L (LGA 775, Legacy BIOS, PCIe Gen1 x16)
- **CPU:** Pentium E6500K @ 3.90 GHz (Wolfdale)
- **Display:** LG 45GX950A 5K2K OLED via DisplayPort 1.4 DSC
- **Kernel:** 7.0.0-rc3 (bleeding edge release candidate)

**Key compatibility note:** The GTX 1660 Super works on Legacy BIOS + PCIe Gen1. It POSTs and displays GRUB/console via VESA framebuffer before driver loads. NVIDIA cards are generally backward compatible with PCIe Gen1 slots (bandwidth limited but functional).

---

## Issue 1: Driver Version Selection

### What We Tried
| Driver | Result |
|--------|--------|
| 570.133.07 | Build failed — open kernel modules have missing symbols |
| 550.163.01 | Build failed — same header include path issues |
| **590.48.01** | **Success** (with patches) — newer driver, better kernel 7.0 support |

### Lesson
Always try the **newest** driver version first. NVIDIA 590.x had `ccflags-y` already in some Kbuild files (not all), making it easier to patch. Older drivers (550/570) had more `EXTRA_CFLAGS` usage.

---

## Issue 2: `EXTRA_CFLAGS` Removed in Kernel 6.15+

### Symptom
```
fatal error: os-interface.h: No such file or directory
fatal error: nv-firmware.h: No such file or directory
fatal error: nv-pci-types.h: No such file or directory
```

Headers physically exist in `common/inc/` but the compiler can't find them.

### Root Cause
Linux kernel 6.15 removed support for `EXTRA_CFLAGS` in out-of-tree module Kbuild files. This variable was deprecated since 2007 but NVIDIA still used it for include paths. When `EXTRA_CFLAGS` is silently ignored, the `-I$(src)/common/inc` include path is never passed to the compiler.

### Fix
Replace `EXTRA_CFLAGS` with `ccflags-y` in all Kbuild files:

```bash
cd /tmp/NVIDIA-Linux-x86_64-590.48.01/
find . -name 'Kbuild' -exec grep -l 'EXTRA_CFLAGS' {} \;
# Patch each file:
sed -i 's/EXTRA_CFLAGS/ccflags-y/g' kernel-open/Kbuild  # if needed
```

NVIDIA 590 already uses `ccflags-y` in most places, but check all Kbuild files. The CachyOS patch collection handles this automatically.

### How to Check
```bash
grep 'EXTRA_CFLAGS' kernel-open/Kbuild kernel/Kbuild 2>/dev/null
# Should return nothing after patching
```

---

## Issue 3: BTF/pahole Build Failure (Kernel 7.0)

### Symptom
Build fails during `gen-btf.sh` — the script that generates BTF (BPF Type Format) debug info for the module. The error is often obscured by later conftest failures.

### Root Cause
Kernel 7.0 changed how `PAHOLE_VARIABLES` is exported in the build system. NVIDIA's `gen-btf.sh` tries to use pahole in a way that's incompatible with kernel 7.0's changes.

### Fix
Apply the CachyOS patch that removes the PAHOLE_VARIABLES dependency:

```
Patch: 0004-HACK-kernel-open-Makefile-Remove-PAHOLE_VARIABLE.patch
Source: https://github.com/CachyOS/kernel-patches/blob/master/7.0/misc/nvidia/
```

This patch removes the BTF generation step entirely. BTF is only needed for BPF debugging of the NVIDIA module — not needed for normal GPU operation.

---

## Issue 4: Kernel 6.19+ API Changes (UVM Module)

### Symptom
```
error: implicit declaration of function 'zone_device_page_init'
error: too many arguments to function 'folio_free'
error: implicit declaration of function 'timer_delete_sync'
```

### Root Cause
Kernel 6.19 changed several internal APIs:
- `zone_device_page_init()` removed
- `folio_free()` signature changed
- `timer_delete_sync()` renamed from `del_timer_sync()`

### Fix
Apply the CachyOS 6.19 API patch:

```
Patch: 0003-Fix-compile-for-6.19.patch
Source: https://github.com/CachyOS/kernel-patches/blob/master/7.0/misc/nvidia/
```

---

## Issue 5: nvidia-uvm.ko (Unified Video Memory) Build Failure

### Symptom
Main `nvidia.ko` builds fine, but `nvidia-uvm.ko` fails during modpost with unresolved symbols and conftest errors (e.g., `swiotlb_dma_ops` macro undefined).

### Root Cause
The conftest mechanism (NVIDIA's kernel feature detection) fails when BTF generation is broken (Issue 3). Conftest tests don't run → macros are left undefined → UVM build fails with unrelated-looking errors. Fixing Issue 3 (BTF) cascades to fix UVM conftest.

### Initial Workaround
Install without UVM: `nvidia-installer --no-unified-memory`

This works for display + OpenGL but breaks CUDA and hardware video decode (VA-API needs CUDA init).

### Proper Fix
1. Apply ALL three patches (Issues 2, 3, 4)
2. Build with UVM enabled (no `--no-unified-memory`)
3. Load UVM with HMM disabled: `options nvidia_uvm uvm_disable_hmm=1` in `/etc/modprobe.d/nvidia-uvm.conf`

HMM (Heterogeneous Memory Management) requires features not available on older CPUs. Disabling it doesn't affect video decode or CUDA compute.

---

## Issue 6: Mesa GLX Conflict

### Symptom
```
(EE) GLX: Another vendor is already registered for screen 0
```
`glxinfo` returns nothing. OpenGL broken.

### Root Cause
Mesa's `libglx.so` (GLX server module) loads before NVIDIA's `libglxserver_nvidia.so`. Mesa registers as the GLX vendor first, then NVIDIA's module can't register.

### What NOT to Do
**Do not delete Mesa's `libglx.so`!** NVIDIA's GLX server module depends on it as a base wrapper. Removing it breaks GLX entirely.

### Fix
The "Another vendor already registered" message is actually **informational, not fatal** in most cases. NVIDIA's NV-GLX extension still loads via its own path. The fix is to ensure `xorg.conf` explicitly selects the `nvidia` driver:

```bash
nvidia-xconfig  # Generates /etc/X11/xorg.conf with NVIDIA driver
```

Verify:
```bash
glxinfo | grep "OpenGL renderer"
# Should show: NVIDIA GeForce GTX 1660 SUPER/PCIe/SSE2
```

If GLX truly doesn't work, check that `/usr/lib/xorg/modules/extensions/` has NVIDIA's `libglxserver_nvidia.so` and that `xorg.conf` has `Driver "nvidia"` in the Device section.

---

## Issue 7: Display Output Name Change

### Symptom
After switching from AMD (amdgpu) to NVIDIA, the display shows nothing or wrong resolution after `startx`.

### Root Cause
AMD names outputs `DP-1`, `DP-2`, etc. NVIDIA names them `DP-0`, `DP-1`, etc. If your `~/.xinitrc` has:
```bash
xrandr --output DP-1 --mode 5120x2160  # AMD naming
```
It silently fails on NVIDIA because the output is `DP-0`.

### Fix
Update `~/.xinitrc` with the correct NVIDIA output name:
```bash
xrandr --output DP-0 --mode 5120x2160 --rate 165
```

Check available outputs: `xrandr --query`

---

## Issue 8: nvidia-drm.modeset=1 Required

### Symptom
nvidia-vaapi-driver fails initialization:
```
NVD: Failed to initialize — no DRM device
```
Or display doesn't work at native resolution.

### Root Cause
The NVIDIA DRM (Direct Rendering Manager) kernel module needs modesetting enabled to export DMA-BUF surfaces and support proper display management.

### Fix
Add to kernel command line in `/boot/grub/grub.cfg`:
```
linux /boot/vmlinuz-7.0.0-rc3 root=... ro nvidia-drm.modeset=1
```

Verify after reboot:
```bash
cat /sys/module/nvidia_drm/parameters/modeset
# Should print: Y
```

---

## Complete Build Procedure

### Prerequisites
```bash
# Kernel source and headers available
ls /lib/modules/$(uname -r)/build/  # Must exist

# Required tools
which cc make  # GCC and make
```

### Step 1: Download Driver and Patches
```bash
cd /sources/tarballs

# Download NVIDIA driver (use latest 590.x or newer)
curl -LO https://us.download.nvidia.com/XFree86/Linux-x86_64/590.48.01/NVIDIA-Linux-x86_64-590.48.01.run

# Download CachyOS patches for your kernel version
# Check: https://github.com/CachyOS/kernel-patches/tree/master/7.0/misc/nvidia/
curl -LO .../0003-Fix-compile-for-6.19.patch
curl -LO .../0004-HACK-kernel-open-Makefile-Remove-PAHOLE_VARIABLE.patch
```

### Step 2: Extract and Patch
```bash
chmod +x NVIDIA-Linux-x86_64-590.48.01.run
./NVIDIA-Linux-x86_64-590.48.01.run --extract-only
cd NVIDIA-Linux-x86_64-590.48.01/

# Apply patches
patch -p1 < /sources/tarballs/0003-Fix-compile-for-6.19.patch
patch -p1 < /sources/tarballs/0004-HACK-kernel-open-Makefile-Remove-PAHOLE_VARIABLE.patch

# Verify EXTRA_CFLAGS is gone
grep -r 'EXTRA_CFLAGS' kernel-open/Kbuild kernel/Kbuild
# Should return nothing
```

### Step 3: Install
```bash
# Stop X if running
killall X 2>/dev/null

# Install with all modules (including UVM)
./nvidia-installer \
  --no-questions \
  --ui=none \
  --kernel-source-path=/lib/modules/$(uname -r)/build \
  --kernel-output-path=/lib/modules/$(uname -r)/build

# If UVM still fails, install without it first:
# ./nvidia-installer --no-unified-memory ...
# Then manually build UVM later (see Issue 5)
```

### Step 4: Configure
```bash
# Generate xorg.conf
nvidia-xconfig

# Add UVM HMM workaround
echo 'options nvidia_uvm uvm_disable_hmm=1' > /etc/modprobe.d/nvidia-uvm.conf

# Add kernel parameter (edit /boot/grub/grub.cfg)
# Append to linux line: nvidia-drm.modeset=1

# Update display output in ~/.xinitrc
# Change DP-1 (AMD) to DP-0 (NVIDIA)
```

### Step 5: Reboot and Verify
```bash
reboot

# After reboot:
nvidia-smi                    # Should show GPU info
cat /proc/driver/nvidia/version  # Driver version
lsmod | grep nvidia           # nvidia, nvidia_modeset, nvidia_drm, nvidia_uvm
cat /sys/module/nvidia_drm/parameters/modeset  # Y
glxinfo | grep "OpenGL renderer"  # NVIDIA GeForce GTX 1660 SUPER
```

---

## Patch Compatibility Matrix

| Kernel | EXTRA_CFLAGS Fix | BTF/pahole Fix | 6.19 API Fix | Notes |
|--------|:---:|:---:|:---:|-------|
| < 6.15 | Not needed | Not needed | Not needed | Stock driver works |
| 6.15 - 6.18 | **Required** | Not needed | Not needed | |
| 6.19 - 6.x | **Required** | Not needed | **Required** | |
| 7.0-rcX | **Required** | **Required** | **Required** | All 3 patches needed |

---

## Troubleshooting Quick Reference

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `fatal error: os-interface.h` | `EXTRA_CFLAGS` ignored | Replace with `ccflags-y` |
| `gen-btf.sh` failures | Kernel 7.0 pahole changes | Apply BTF patch |
| `zone_device_page_init` missing | Kernel 6.19 API change | Apply 6.19 API patch |
| nvidia-uvm.ko unresolved symbols | BTF failure cascading | Fix BTF first, then rebuild |
| "Another vendor registered" GLX | Mesa/NVIDIA GLX conflict | Run `nvidia-xconfig`, usually harmless |
| No display after startx | Wrong output name | Check `xrandr --query`, use DP-0 not DP-1 |
| VA-API init fails | Missing `nvidia-drm.modeset=1` | Add to kernel command line |
| CUDA error 999 | nvidia-uvm not loaded | Load UVM, or disable HMM |
| Display at wrong resolution | No xorg.conf | Run `nvidia-xconfig` |

---

## CachyOS Patches — Where to Find Them

CachyOS maintains the most up-to-date NVIDIA kernel patches:

```
https://github.com/CachyOS/kernel-patches/tree/master/<kernel-version>/misc/nvidia/
```

Replace `<kernel-version>` with your major kernel version (e.g., `7.0`, `6.19`).

These patches are tested against each kernel release and updated promptly. They are the de facto community fix for running NVIDIA on bleeding-edge kernels.

---

## Files Modified on lfs-tiny

| File | Purpose |
|------|---------|
| `/boot/grub/grub.cfg` | `nvidia-drm.modeset=1` kernel parameter |
| `/etc/X11/xorg.conf` | Generated by `nvidia-xconfig` |
| `/etc/modprobe.d/nvidia-uvm.conf` | `options nvidia_uvm uvm_disable_hmm=1` |
| `~/.xinitrc` | Display output `DP-0`, resolution, refresh rate |
| `/etc/profile.d/nvidia-vaapi.sh` | `LIBVA_DRIVER_NAME=nvidia`, `NVD_BACKEND=direct` |
| `/usr/local/bin/firefox` | Wrapper with NVIDIA env vars |

## Driver Source Location
```
/tmp/NVIDIA-Linux-x86_64-590.48.01/
```
Keep this around — needed to rebuild modules after kernel upgrades.
