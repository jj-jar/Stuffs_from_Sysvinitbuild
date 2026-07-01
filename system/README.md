# ─── SECTION 1: LFS DESKTOP SYSTEM CORE ARCHITECTURE ───
- **Base Framework:** Custom Multilib Linux From Scratch (LFS / Systemd-Free)
- **Display Server Backend:** Sway Wayland Compositor running over NVIDIA DRM
- **Terminal Workspace Engine:** Foot Terminal Emulator

### 🛠️ Global Executable Binary Path Sync:
Exported inside `~/.bashrc` to ensure background scripts can see system tools:
`export PATH="/home/jelly/.local/bin:/usr/local/bin:/usr/bin:/bin:$PATH"`

### 🎛️ Multi-Monitor Remote Cockpit Interaction Array (Sway)
- **Mod + F1:** Launch Central Interactive System Manual Menu
- **Mod + F2:** Launch Center-Floating Terminal Subscription Cockpit Feed Panel
- **Sway Shell Hook:** `bindsym $mod+F2 exec foot -T "LFS-Subscription-Cockpit" /home/jelly/.local/bin/yt-feed`

### 🌐 Firefox ESR Source Compilation Blueprint
- **Version Built:** Firefox 140.11.0esr (BLFS Development Tree)
- **Engine Optimization:** Rust-SIMD enabled, local system Python translation overrides.

#### 📦 Crucial Multilib Dependency Mapping
Firefox requires several system libraries that Meson/Ninja place in 64-bit target paths. Ensure `pkg-config` scans these exact arrays before building:
```bash
export PKG_CONFIG_PATH=/usr/lib64/pkgconfig:/usr/lib/pkgconfig:/usr/share/pkgconfig
```

#### 🔊 Non-Systemd / Pure SysVinit Audio Override
Modern Firefox build scripts reject `--disable-pulseaudio`. To bypass the restriction without installing a full PulseAudio daemon service layer, create a dummy package configuration map:
```bash
# /usr/lib/pkgconfig/libpulse.pc
Name: libpulse
Description: Dummy PulseAudio Client Interface for ALSA Fallback
Version: 14.0.0
Libs: -lasound
Cflags:
```

#### 🧩 Critical Toolchain Code Patches Applied

1. **WebRender `COUNT` Array Syntax Crash:**
   Modern versions of system `cbindgen` output an out-of-scope `COUNT` variable that breaks the C++ template compilation phase. Inject a global macro fallback into the master template file:
   ```bash
   sed -i '/namespace webrender {/i #ifndef COUNT\n#define COUNT 7\n#endif' gfx/webrender_bindings/webrender_ffi.h
   ```

2. **Rust 1.96 Lifetime Lint Fatal Error (`libgkrust.a`):**
   The modern Rust compiler flags lifetime elision anomalies as hard errors when `#![deny(warnings)]` is set. Force the compiler to relax the check inside the binding tree:
   ```bash
   sed -i '/#!\[deny(warnings)\]/a #![allow(mismatched_lifetime_syntaxes)]' gfx/webrender_bindings/src/lib.rs
   ```

#### 🏁 Post-Build System Execution
```bash
# Build environment command block
export MACH_BUILD_PYTHON_NATIVE_PACKAGE_SOURCE=none
export MOZBUILD_STATE_PATH=\${PWD}/mozbuild
./mach build

# Runtime library linking rule (required for libdav1d.so.7 localization)
echo "/usr/lib64" >> /etc/ld.so.conf && ldconfig
```

### 🛠️ Historical Build & Compilation Log
Timeline of major source-code compilation steps captured during system setup:
```bash
   46  startway
  168  starway
  169  startway
  358  curl -k -s -A "Mozilla/5.0" "https://youtube.com" | tr -d '\n\r' | sed 's/<entry>/\n/g' | grep -A 1 "<title>"
  423  startway
  474  rm -Rf rustc-1.96.0-src.tar.xz 
  480  startway
  485  startway
  486  startway
  487  startway
  509  # 1. Peek inside your main wiki script to see what paths it targets
Firefox requires several system libraries that Meson/Ninja place in 64-bit target paths. Ensure `pkg-config` scans these exact arrays before building:
   sed -i '/namespace webrender {/i #ifndef COUNT\n#define COUNT 7\n#endif' gfx/webrender_bindings/webrender_ffi.h
   sed -i '/#!\[deny(warnings)\]/a #![allow(mismatched_lifetime_syntaxes)]' gfx/webrender_bindings/src/lib.rs
  530  history | grep -E 'gcc|clang|make|tar|patch|sed|configure' > /home/jelly/doc-wiki/system/install_history_scratch.txt
```

### 💾 Physical Drive Partition Layout Matrix
- **`/dev/nvme0n1` (931.5G):** Primary OS Solid State Storage Drive
  - `nvme0n1p1` (954M): EFI System Partition (`/boot/efi`)
  - `nvme0n1p2` (14.9G): System Memory Virtual Page Paging Space (`[SWAP]`)
  - `nvme0n1p3` (915.7G): Core Linux From Scratch Root File System (`/`)
- **`/dev/nvme1n1` (931.5G):** Secondary Multi-Boot/Storage Solid State Storage Drive
  - Includes mixed Windows/Linux file structures (`ntfs`, `vfat`, `ext4`)
- **`/dev/sda1` (12.7T):** High-Capacity Massive Data Array (Ext4 File System)
- **`/dev/sdb2` (12.7T):** High-Capacity Massive Portability Array (ExFAT File System)

### 🆔 Active Operating System Profile
- **OS Identity:** Multilib Linux From Scratch (MLFS / Version #a59b)
- **Development Codename:** JakesJellyJar (System Hostname Target Node: jjj)
- **Primary Toolchain Compiler:** GNU GCC Version 16.1.0
- **Base Infrastructure Reference Layer:** Systemd-Free Architecture Profile
