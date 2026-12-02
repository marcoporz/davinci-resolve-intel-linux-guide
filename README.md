# DaVinci Resolve Studio 21 on Arch Linux / EndeavourOS with Intel HD 520 (Skylake) — Complete Guide

**Keywords:** DaVinci Resolve Linux, DaVinci Resolve Arch Linux, EndeavourOS, Intel HD Graphics 520, Intel Skylake, Rusticl, OpenCL, Mesa, Wayland, X11, xcb, H.264 export missing, H.265, FFmpeg Encoder Plugin, VAAPI, AUR, Blackmagic Design, Resolve Studio 21.1.1.

> A practical, tested guide to running **DaVinci Resolve Studio 21.1.1** on **Arch Linux / EndeavourOS** with an **Intel HD Graphics 520 (Skylake Gen9)** iGPU.
>
> It covers the parts that usually break: OpenCL, Rusticl, Wayland, the missing H.264 encoder, the "some missing packages detected" message, license permissions, and 8 GB RAM tuning.
>
> This is an **unofficial community guide**. DaVinci Resolve is proprietary software from Blackmagic Design. Intel Gen9 graphics are not officially supported by Resolve. Use this guide at your own risk and keep backups.

If this guide saves you hours, please star the repo and share it with someone who is fighting the same issues.

---

## Table of contents

- [What this guide covers](#what-this-guide-covers)
- [Tested configuration](#tested-configuration)
- [Before you start](#before-you-start)
- [Quick start (TL;DR)](#quick-start-tldr)
- [Step 1 — Update the system and install build tools](#step-1--update-the-system-and-install-build-tools)
- [Step 2 — Enable OpenCL with Rusticl](#step-2--enable-opencl-with-rusticl)
- [Step 3 — Install DaVinci Resolve Studio](#step-3--install-davinci-resolve-studio)
- [Step 4 — Post-install fixes](#step-4--post-install-fixes)
- [Step 5 — First launch and license](#step-5--first-launch-and-license)
- [Step 6 — Fix "some missing packages detected"](#step-6--fix-some-missing-packages-detected)
- [Step 7 — Add H.264 / H.265 / AV1 / AAC export](#step-7--add-h264--h265--av1--aac-export)
- [Step 8 — Performance tuning on 8 GB RAM](#step-8--performance-tuning-on-8-gb-ram)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Uninstall](#uninstall)
- [Free version users](#free-version-users)
- [Credits](#credits)
- [License](#license)

---

## What this guide covers

This is the full path from a clean EndeavourOS/Arch install to a working Resolve Studio timeline with GPU acceleration:

- Intel Gen9 (HD 520) OpenCL via **Mesa Rusticl** — the current Intel NEO runtime dropped Gen9 support.
- **Wayland** workaround: run Resolve through XWayland with `QT_QPA_PLATFORM=xcb`.
- AUR packaging fixes for the bundled `glib` / `libc++` conflicts.
- The hidden **`.ddm` Extras** packages that the AUR package does not copy, and the "some missing packages detected" warning.
- The missing **H.264 encoder** on Linux and the **FFmpeg Encoder Plugin** that adds H.264/H.265/AV1/AAC export.
- License directory permissions, `/etc/pki/tls`, desktop launcher, and log checks.
- Realistic performance advice for **8 GB RAM** and a 2-core/4-thread Skylake CPU.

If you use the **free version**, read the separate guide: [FREE-VERSION-CODECS.md](FREE-VERSION-CODECS.md). It explains what is missing on Linux and the legal FFmpeg workarounds. It does **not** contain cracks or license bypasses.

---

## Tested configuration

| Component | Version / model |
|---|---|
| Distribution | EndeavourOS (Arch-based), KDE Plasma, Wayland session |
| Kernel | 7.3.6-arch1-2 |
| CPU | Intel Core i5-6300U (2 cores / 4 threads, Skylake, AVX2) |
| GPU | Intel HD Graphics 520 (Skylake GT2, Gen9) |
| RAM | 7.6 GiB usable (8 GB), swap enabled |
| Mesa | 26.3.1 |
| OpenCL | `opencl-mesa` + `libclc`, Rusticl, OpenCL 3.1 |
| Resolve | DaVinci Resolve Studio 21.1.1 |
| Encoder plugin | `davinci-ffmpeg-encoder-plugin` 1.5.1 |
| Display server | Wayland (KWin), Resolve forced to X11/XWayland |

Expected GPU detection in the Resolve log:

```text
Detected 1 GPUs:
  - "Intel Mesa HD Graphics 520 (SKL GT2)" ... <- Main Display GPU
    Integrated, 7.6 GiB VRAM
    Matches: OpenCL
Selected compute API: OpenCL
Initialized OpenGL 4.6 (requested 4.5) on device 'Intel Mesa Intel(R) HD Graphics 520 (SKL GT2)'
```

> The iGPU shares system RAM. Resolve reports the full 7.6 GiB as "VRAM", but it is not dedicated memory. On an 8 GB machine, proxies and a 1080p timeline are your friends.

---

## Before you start

You need:

- **Arch Linux or an Arch-based distro** (EndeavourOS, CachyOS, Manjaro, etc.).
- An **Intel Gen9 iGPU** (HD 510/520/530/540/550/560, Iris 540/550/580, etc.). The guide should also work on other Intel iGPUs supported by Rusticl, but the tested path is HD 520.
- **~25 GB free disk space**: the official installer is about 11 GB, the installed app about 15 GB, and the Extras about 2.3 GB.
- **8 GB RAM minimum** (16 GB recommended). Resolve will run on 8 GB, but it will swap under load.
- A **valid DaVinci Resolve Studio license** if you use Studio. This guide does not provide or bypass licenses.
- Internet access for AUR packages and the official installer.
- Basic comfort with a terminal. Every command is copy-paste ready.

> **Legal note:** DaVinci Resolve Studio is commercial software. Use your own license. Do not use cracked binaries, patched licenses, or "unlock" scripts. They are illegal, often contain malware, and are not supported by this guide.

---

## Quick start (TL;DR)

For experienced Arch users, this is the whole path:

```bash
# 1. Base tools
sudo pacman -Syu --needed base-devel git clinfo

# 2. OpenCL via Rusticl (Intel Gen9)
sudo pacman -S --needed opencl-mesa libclc
echo 'RUSTICL_ENABLE=iris' > "$HOME/.config/environment.d/99-rusticl.conf"
export RUSTICL_ENABLE=iris
clinfo | grep -E 'Platform Name|Device Name|Device Version'

# 3. Resolve Studio from the AUR (or build from your local .run)
yay -S --needed davinci-resolve-studio

# 4. Post-install fixes
sudo mkdir -p /etc/pki && sudo ln -sfn /etc/ssl /etc/pki/tls
sudo chown -R "$USER":"$USER" /opt/resolve/.license
sudo tee /usr/local/bin/davinci-resolve-studio >/dev/null <<'EOF'
#!/bin/sh
export RUSTICL_ENABLE=iris
export QT_QPA_PLATFORM=xcb
exec /opt/resolve/bin/resolve "$@"
EOF
sudo chmod 0755 /usr/local/bin/davinci-resolve-studio

# 5. Launch
davinci-resolve-studio
```

Then install the H.264 encoder plugin:

```bash
yay -S --needed davinci-ffmpeg-encoder-plugin
```

And if Resolve complains about missing packages, preload the Extras:

```bash
# after extracting the official .run with --appimage-extract
sudo ./squashfs-root/.ddm/ddmx --dst=/opt/resolve/Extras
```

The detailed explanations are below.

---

## Step 1 — Update the system and install build tools

```bash
sudo pacman -Syu
sudo pacman -S --needed base-devel git clinfo
```

`clinfo` is used to verify OpenCL. `base-devel` and `git` are needed to build AUR packages.

If you do not have an AUR helper, install `yay`:

```bash
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
cd ..
```

`paru` works the same way. The rest of the guide uses `yay`; replace it with `paru` if you prefer.

---

## Step 2 — Enable OpenCL with Rusticl

### Why Rusticl instead of the Intel NEO runtime?

Resolve needs an OpenCL platform. The old Intel NEO runtime (`intel-compute-runtime`) used to support Gen9, but current releases dropped Gen9. The legacy NEO packages conflict with the current `intel-gmmlib` required by `intel-media-driver`.

**Mesa Rusticl** is the clean path: it is part of Mesa, supports Gen9 through the Iris Gallium driver, and does not conflict with the media driver.

### Install

```bash
sudo pacman -S --needed opencl-mesa libclc
```

`opencl-mesa` pulls in `clang-libs`, `spirv-llvm-translator`, `spirv-tools`, and `libclc`. If your package manager asks for an OpenCL provider, choose `opencl-mesa`.

### Enable the Iris backend

For the current session:

```bash
export RUSTICL_ENABLE=iris
```

For future logins (systemd user environment):

```bash
mkdir -p "$HOME/.config/environment.d"
echo 'RUSTICL_ENABLE=iris' > "$HOME/.config/environment.d/99-rusticl.conf"
```

The wrapper in [Step 4](#step-4--post-install-fixes) also exports this variable, so the desktop launcher works even before you log out.

### Verify

```bash
RUSTICL_ENABLE=iris clinfo | grep -E 'Platform Name|Device Name|Device Vendor|Device Version'
```

Expected output:

```text
Platform Name     rusticl
Device Name       Mesa Intel(R) HD Graphics 520 (SKL GT2)
Device Vendor     Intel
Device Version    OpenCL 3.1
```

If you see `Number of platforms 0`:

- confirm `RUSTICL_ENABLE=iris` is set in the same shell;
- confirm `libclc` is installed;
- check that `/dev/dri/renderD128` exists and your user can access it (`ls -l /dev/dri`);
- try `RUSTICL_DEBUG=1` (newer Mesa uses different debug flags, but the error text is still useful).

A Rusticl warning like this is normal and harmless:

```text
=== Rusticl warning: Patched Mesa libclc not detected. Upstream libclc may contain known bugs ... ===
```

Arch's `libclc` works for this setup. The warning is about a patched libclc build; it does not prevent Resolve from running.

---

## Step 3 — Install DaVinci Resolve Studio

### Option A — AUR (recommended)

```bash
yay -S --needed davinci-resolve-studio
```

The AUR package downloads the official Blackmagic installer, extracts it, applies the `patchelf` fixes, removes the bundled `glib`/`libc++` that conflict with Arch, installs the desktop files, and creates `/opt/resolve`.

If `yay` asks which package provides `opencl-driver`, choose `opencl-mesa`. If it asks to clean the build directory, say yes.

### Option B — Build from your local `.run` (what we did)

If you already downloaded the official `.run` (for example `DaVinci_Resolve_Studio_21.1.1_Linux.run`), you can avoid downloading another 11 GB:

```bash
git clone https://aur.archlinux.org/davinci-resolve-studio.git
cd davinci-resolve-studio
# Put DaVinci_Resolve_Studio_21.1.1_Linux.run in this directory.
# Edit PKGBUILD:
#   source=("DaVinci_Resolve_Studio_${pkgver}_Linux.run")
#   sha256sums=('SKIP')
makepkg -d --noconfirm
sudo pacman -U davinci-resolve-studio-*.pkg.tar.zst
```

The package is large (about 13 GB uncompressed). Use `PKGEXT='.pkg.tar'` to skip compression and save build time:

```bash
PKGEXT='.pkg.tar' makepkg -d --noconfirm
```

The AUR package's `prepare()` step runs `patchelf` on every ELF file. On a 2-core laptop this can take 20–40 minutes. That is normal. Do not interrupt it.

### What the AUR package fixes

- Removes bundled `libglib-2.0`, `libgio-2.0`, `libgmodule-2.0`, `libgobject-2.0` and symlinks the system versions.
- Removes bundled `libc++` / `libc++abi` and symlinks the system versions.
- Sets the correct `RUNPATH` for `/opt/resolve/libs` and the plugin directories.
- Installs desktop files, icons, MIME types, and udev rules.
- Adds `StartupWMClass=resolve` so the window groups correctly in KDE.

These fixes prevent the classic `undefined symbol` and `libc++.so.1: version not found` errors.

---

## Step 4 — Post-install fixes

### 4.1 — `/etc/pki/tls` symlink

Resolve is built for Rocky Linux and expects the Red Hat-style `/etc/pki/tls` path for some SSL/license operations. Arch uses `/etc/ssl`.

```bash
sudo mkdir -p /etc/pki
sudo ln -sfn /etc/ssl /etc/pki/tls
```

### 4.2 — License directory ownership

The AUR package creates `/opt/resolve/.license` as `root:root` with mode `0755`. Resolve runs as your user and must be able to write the activation file (`blackmagic.lic`).

```bash
sudo chown -R "$USER":"$USER" /opt/resolve/.license
```

If you previously activated a license and the file is root-owned, this also fixes later activation/deactivation issues. Do **not** run Resolve as root.

### 4.3 — Launcher wrapper (Rusticl + X11)

Resolve 21 on Wayland can produce a black screen, broken input, or fail to start. Run it through XWayland by forcing `QT_QPA_PLATFORM=xcb`, and export `RUSTICL_ENABLE=iris` so OpenCL works even if the session variable is missing.

```bash
sudo tee /usr/local/bin/davinci-resolve-studio >/dev/null <<'EOF'
#!/bin/sh
export RUSTICL_ENABLE=iris
export QT_QPA_PLATFORM=xcb
exec /opt/resolve/bin/resolve "$@"
EOF
sudo chmod 0755 /usr/local/bin/davinci-resolve-studio
```

Test it:

```bash
davinci-resolve-studio
```

### 4.4 — Desktop launcher

The package's system desktop file calls `/opt/resolve/bin/resolve` directly, bypassing the wrapper. Create a user-level override:

```bash
mkdir -p "$HOME/.local/share/applications"
cat > "$HOME/.local/share/applications/DaVinciResolve.desktop" <<'EOF'
[Desktop Entry]
Version=1.0
Type=Application
Name=DaVinci Resolve
GenericName=DaVinci Resolve
Comment=Professional video editing, color, VFX and audio post
Path=/opt/resolve/
Exec=/usr/local/bin/davinci-resolve-studio %u
Terminal=false
MimeType=application/x-resolveproj;
Icon=davinci-resolve
StartupNotify=true
StartupWMClass=resolve
Categories=AudioVideo;Video;
EOF
update-desktop-database "$HOME/.local/share/applications" 2>/dev/null || true
```

The user-level file overrides `/usr/share/applications/DaVinciResolve.desktop` because it has the same filename. If your desktop environment still launches the old one, log out and back in, or run `kbuildsycoca6` on Plasma 6.

### 4.5 — Optional: system-wide Rusticl variable

```bash
mkdir -p "$HOME/.config/environment.d"
echo 'RUSTICL_ENABLE=iris' > "$HOME/.config/environment.d/99-rusticl.conf"
```

This takes effect at the next login. The wrapper already handles the current session.

---

## Step 5 — First launch and license

Launch from the terminal first, so you can see errors:

```bash
davinci-resolve-studio
```

The first launch can take 1–3 minutes on a slow laptop. Watch the log in another terminal:

```bash
tail -f "$HOME/.local/share/DaVinciResolve/logs/ResolveDebug.txt"
```

Look for these lines:

```text
Detected 1 GPUs:
  - "Intel Mesa HD Graphics 520 (SKL GT2)" ... <- Main Display GPU
    Matches: OpenCL
Selected compute API: OpenCL
Initialized OpenGL 4.6 (requested 4.5) on device 'Intel Mesa Intel(R) HD Graphics 520 (SKL GT2)'
```

Activate Resolve Studio with your own license in the activation dialog. The license file is written to:

```text
/opt/resolve/.license/blackmagic.lic
```

If activation fails:

- confirm `/opt/resolve/.license` is owned by your user and writable;
- confirm `/etc/pki/tls` exists and points to `/etc/ssl`;
- check the log for `LeManager` errors;
- make sure you are online if your license requires activation;
- do not run Resolve with `sudo`.

Harmless messages on an Intel system:

```text
Failed to load NvEncodeAPI library.
libDeckLinkAPI.so: cannot open shared object file
```

They mean "no NVIDIA encoder" and "no DeckLink card", not a broken install.

---

## Step 6 — Fix "some missing packages detected"

After the first launch you may see:

```text
CRITICAL_DDM: Missing Packages Detected
Some required packages were missing and have been queued for download.
```

And in the log:

```text
DDM | Missing pre-loaded package(s) [4-BBJ0l6], [9cx2Nhyv]
DDM | No packages installed.
DDM | Package [4-BBJ0l6] download attempt 1/3 failed ... invalid chunk file '/opt/resolve/Extras/...dpc31'
```

### Why it happens

The official AppImage contains a hidden `.ddm` directory with two preloaded packages (about 2.25 GiB total). The AUR PKGBUILD copies `squashfs-root/*` with a glob, which **does not match dotfiles**, so `.ddm` is not installed. Resolve then tries to download the packages into `/opt/resolve/Extras`, which is root-owned and not writable by your user. The download fails with "invalid chunk file".

### Option A — Let Resolve download them

Give your user ownership of the Extras directory:

```bash
sudo chown -R "$USER":"$USER" /opt/resolve/Extras
```

Restart Resolve and let the Download Manager finish. The packages are about 2.25 GiB. This is the easiest option if your connection is good.

### Option B — Preload them from the official AppImage (recommended)

If you still have the official `.run` (or the AUR build directory), use the bundled `ddmx` tool to install the packages offline:

```bash
chmod +x DaVinci_Resolve_Studio_21.1.1_Linux.run
./DaVinci_Resolve_Studio_21.1.1_Linux.run --appimage-extract
sudo ./squashfs-root/.ddm/ddmx --dst=/opt/resolve/Extras
```

You should see:

```text
Installing 9cx2Nhyvrk5lX-MszE0rYfkL4hhj6rLlLr1djoMaRBY.dpb1: 2.23 GiB -> 2.24 GiB
Installing 4-BBJ0l62_pVMKZnAQwHp_LTm3qPiMFKzje2NnLrcYs.dpb1: 18.5 MiB -> 18.7 MiB
== SUCCESS
```

On the next launch, the log should say:

```text
DDM | 2 known packages installed totalling 2.25 GiB: [4-BBJ0l6], [9cx2Nhyv]
```

If you no longer have the `.run`, download it from Blackmagic or use Option A.

---

## Step 7 — Add H.264 / H.265 / AV1 / AAC export

### Why H.264 is missing

On Linux, Resolve Studio does not ship a built-in software H.264 encoder. The Deliver page may show **H.265** but not **H.264**, and the log says:

```text
Failed to find text 'H.264' in combo-box
```

This is not a bug in your install and it is not fixed by installing `x264` system-wide. Resolve does not use system codecs for the Deliver page.

### The fix: FFmpeg Encoder Plugin

The **FFmpeg Encoder Plugin** by Edvin Nilsson adds H.264, H.265, AV1, and AAC encoders to Resolve Studio using FFmpeg. It supports CPU encoding (x264/x265/SVT-AV1) and hardware encoding via VAAPI, Vulkan, and NVENC.

Install from the AUR:

```bash
yay -S --needed davinci-ffmpeg-encoder-plugin
```

Or build it manually:

```bash
git clone https://aur.archlinux.org/davinci-ffmpeg-encoder-plugin.git
cd davinci-ffmpeg-encoder-plugin
makepkg -si
```

The plugin is installed to:

```text
/opt/resolve/IOPlugins/ffmpeg_encoder_plugin.dvcp.bundle/Contents/Linux-x86-64/ffmpeg_encoder_plugin.dvcp
```

Verify that Resolve loaded it. After a restart, the log should contain:

```text
Plugin Repository :: loaded plugin [...] at /opt/resolve/IOPlugins/ffmpeg_encoder_plugin.dvcp.bundle/Contents/Linux-x86-64/ffmpeg_encoder_plugin.dvcp
```

### Intel VAAPI check

For hardware H.264 encoding on Intel, install the media driver and check VAAPI:

```bash
sudo pacman -S --needed intel-media-driver libva-utils
vainfo | grep -E 'Driver version|VAProfileH264.*Enc|VAProfileHEVC.*Enc'
```

Expected on HD 520:

```text
Driver version: Intel iHD driver for Intel(R) Gen Graphics - 26.3.5
VAProfileH264High : VAEntrypointEncSlice
VAProfileHEVCMain : VAEntrypointEncSlice
```

### Use it in Resolve

1. Restart Resolve.
2. Open the **Deliver** page.
3. In the **Format** / **Codec** dropdowns, look for the codecs ending in **`(FFmpeg)`**:
   - `x264 8-bit 4:2:0 (FFmpeg)` — CPU, works everywhere.
   - `VAAPI 8-bit 4:2:0 (FFmpeg)` — Intel hardware H.264.
   - `x265 ... (FFmpeg)` / `VAAPI ... (FFmpeg)` — H.265.
   - `SVT-AV1 ... (FFmpeg)` — AV1.
   - `AAC ... (FFmpeg)` — AAC audio.
4. Pick **8-bit 4:2:0** for H.264. Gen9 H.264 VAAPI is 8-bit; 10-bit H.264 is not supported.
5. If VAAPI fails, choose **x264** (CPU). On an i5-6300U it is slower, but it works.

The plugin may log warnings like:

```text
Plugin Warning :: FFmpeg Plugin :: Encoder 'h264_vaapi' is not supported with format 'p010le'
```

That is expected for 10-bit. Use an 8-bit (`nv12`) output.

> The FFmpeg plugin is for **DaVinci Resolve Studio**. It is not a way to unlock Studio codecs in the free version. See [FREE-VERSION-CODECS.md](FREE-VERSION-CODECS.md).

---

## Step 8 — Performance tuning on 8 GB RAM

Resolve's official recommendation is 16 GB RAM (32 GB for 4K). The HD 520 also shares that RAM. On 8 GB, Resolve runs, but you need to be deliberate:

- **Use proxies or optimized media.** Generate 1080p or 720p ProRes Proxy / DNxHR LB proxies for 4K sources.
- **Set the timeline to 1080p.** 4K timelines on a 2-core CPU and 8 GB RAM will struggle.
- **Use DNxHR LB or ProRes Proxy for editing.** They are much lighter than H.264/H.265 long-GOP media.
- **Enable Render Cache** for heavy effects and color nodes.
- **Close Firefox/Chrome** while editing. A browser can easily use 1–2 GB.
- **Keep 10–15 GB free on disk** for cache and render files.
- **Use swap or zram.** The test machine had 8.8 GB swap; `zram-generator` can help, but it is not a substitute for RAM.
- **Render final files with the FFmpeg plugin** (x264/VAAPI) instead of trying to edit in H.264.

Useful checks:

```bash
free -h
swapon --show
df -h /home
```

If Resolve becomes unresponsive, check the log and `dmesg` for OOM kills:

```bash
tail -50 "$HOME/.local/share/DaVinciResolve/logs/ResolveDebug.txt"
sudo dmesg | tail -30
```

---

## Troubleshooting

### Resolve does not start, or the window is black on Wayland

Use the wrapper and force X11:

```bash
QT_QPA_PLATFORM=xcb RUSTICL_ENABLE=iris /opt/resolve/bin/resolve
```

If it works, make sure the desktop file points to `/usr/local/bin/davinci-resolve-studio` (see [Step 4.4](#44--desktop-launcher)).

### `clinfo` shows 0 platforms

- `export RUSTICL_ENABLE=iris`
- `sudo pacman -S --needed opencl-mesa libclc`
- `ls -l /dev/dri` — you should see `card1` and `renderD128`
- `RUSTICL_ENABLE=iris clinfo -l`
- Check that you are not mixing `intel-compute-runtime` (NEO) with Rusticl. Remove the NEO runtime if it is installed and conflicting.

### `Failed to find text 'H.264' in combo-box`

Install the FFmpeg Encoder Plugin ([Step 7](#step-7--add-h264--h265--av1--aac-export)) and restart Resolve. The built-in Linux build does not expose H.264.

### `libglib-2.0.so.0: undefined symbol` or `libgio-2.0.so.0: version not found`

The AUR package should remove the bundled glib and symlink the system libraries. If you built manually, check:

```bash
ls -l /opt/resolve/libs/libglib-2.0.so.0
ldd /opt/resolve/bin/resolve | grep -E 'glib|gio|gobject'
```

Reinstall the AUR package; do not mix files from an old manual install.

### `libc++.so.1: version '...' not found`

Install the system C++ libraries and make sure the AUR package's symlinks exist:

```bash
sudo pacman -S --needed libc++ libc++abi
ls -l /opt/resolve/libs/libc++.so.1 /opt/resolve/libs/libc++abi.so.1
```

### Resolve crashes at startup

- Run it from a terminal and read the output.
- Check the last lines of `~/.local/share/DaVinciResolve/logs/ResolveDebug.txt`.
- Make sure the license directory is writable and `/etc/pki/tls` exists.
- If it crashes right after "Fusion templates changed", try the Extras fix in [Step 6](#step-6--fix-some-missing-packages-detected).
- Test OpenCL outside Resolve with `RUSTICL_ENABLE=iris clinfo`.

### License activation fails

- `sudo chown -R "$USER":"$USER" /opt/resolve/.license`
- `sudo mkdir -p /etc/pki && sudo ln -sfn /etc/ssl /etc/pki/tls`
- Check the log for `LeManager` errors.
- Make sure you are not running Resolve as root.
- Use a valid Studio license. This guide does not provide one.

### H.264 VAAPI fails or produces artifacts

- Use **x264** (CPU) instead.
- Use **8-bit 4:2:0**, not 10-bit.
- Check `vainfo` for `VAProfileH264High : VAEntrypointEncSlice`.
- If `intel-media-driver` fails on your Gen9 variant, try the legacy `libva-intel-driver` and `LIBVA_DRIVER_NAME=i965`, but iHD is the recommended path on Skylake.

### Audio is silent or distorted

Resolve on Linux uses ALSA/PulseAudio/PipeWire. Install the compatibility layer for your setup:

```bash
sudo pacman -S --needed pipewire-alsa pipewire-pulse
```

Then check the default sink:

```bash
pactl info | grep 'Default Sink'
```

### "Failed to load NvEncodeAPI library"

Harmless on Intel/AMD. It means Resolve could not load NVIDIA's encoder library. Ignore it.

### "libDeckLinkAPI.so: cannot open shared object file"

Harmless if you do not have a Blackmagic DeckLink card. Ignore it.

### The "some missing packages detected" message does not go away

Check the DDM lines in the log:

```bash
grep -E 'DDM|pre-loaded|known packages' "$HOME/.local/share/DaVinciResolve/logs/ResolveDebug.txt" | tail -20
```

If it still says `No packages installed`, repeat [Step 6](#step-6--fix-some-missing-packages-detected) and make sure `/opt/resolve/Extras` contains the two package directories.

---

## FAQ

### Is Intel HD 520 officially supported by DaVinci Resolve?

No. Blackmagic officially supports Rocky Linux and a limited set of GPUs. Intel iGPUs are not on the official support list. This guide uses Mesa Rusticl to make Gen9 work, but performance and stability are not guaranteed.

### Why Rusticl instead of Intel NEO?

Current `intel-compute-runtime` releases no longer support Gen9. The legacy NEO packages conflict with the current `intel-gmmlib` required by `intel-media-driver`. Rusticl is part of Mesa, supports Gen9 through Iris, and avoids the conflict.

### Does this work on Wayland?

Yes, with `QT_QPA_PLATFORM=xcb`. Resolve runs through XWayland. The wrapper sets it automatically. If you use KDE's Global Menu widget, remove it if you see input/focus bugs.

### Can I use the free version with this guide?

The install steps are similar, but the free Linux build has major codec limitations. Read [FREE-VERSION-CODECS.md](FREE-VERSION-CODECS.md) for the details and legal workarounds.

### Can I unlock Studio codecs in the free version?

No. There is no legal switch, plugin, or environment variable that turns the free version into Studio. Codec support is licensed. Use the FFmpeg round-trip workflow in the free guide, or buy Studio. Cracks and patched binaries are illegal and unsafe.

### Why is H.264 missing if I have Studio?

On Linux, Resolve Studio does not include a built-in software H.264 encoder. H.265 may be available, but H.264 requires the FFmpeg Encoder Plugin. Install it with `yay -S davinci-ffmpeg-encoder-plugin` and restart Resolve.

### Does the FFmpeg plugin work with NVIDIA or AMD?

Yes. It supports x264/x265/SVT-AV1 on the CPU, VAAPI on Intel/AMD, Vulkan video, and NVENC on NVIDIA. This guide focuses on Intel VAAPI and x264 because the test machine is an Intel HD 520.

### Will this survive Resolve updates?

Usually, but not always. A new Resolve version may change the AUR package, the plugin ABI, or the GPU detection. Check the AUR package and the plugin's releases before updating. Keep the working package versions if you need stability.

### Is 8 GB RAM enough?

It runs, but it is below the official recommendation. Use proxies, a 1080p timeline, DNxHR LB/ProRes Proxy, and close memory-hungry apps. 16 GB makes a big difference.

### Why does Resolve report 7.6 GiB of VRAM on an iGPU?

The iGPU uses shared system memory. Resolve reports the shared aperture as VRAM. It is not dedicated memory, so the actual available memory is much lower under load.

---

## Uninstall

```bash
sudo pacman -Rns davinci-resolve-studio davinci-ffmpeg-encoder-plugin
rm -rf "$HOME/.local/share/DaVinciResolve"
sudo rm -rf /opt/resolve
```

> Back up your projects and databases first. `~/.local/share/DaVinciResolve` contains configuration and database files, not your original media, but removing it will remove your project database and settings.

To remove the wrapper and desktop override:

```bash
sudo rm -f /usr/local/bin/davinci-resolve-studio
rm -f "$HOME/.local/share/applications/DaVinciResolve.desktop"
```

---

## Free version users

The free Linux build is a different story: it does not include H.264/H.265/AAC support, and the FFmpeg plugin is Studio-only. See the dedicated guide:

**[FREE-VERSION-CODECS.md](FREE-VERSION-CODECS.md)** — codec limitations, FFmpeg transcode workflows, and legal alternatives.

---

## Credits

- **Blackmagic Design** for DaVinci Resolve.
- **Mesa / Rusticl** developers for OpenCL on Intel Gen9.
- **Arch Linux AUR** maintainers of `davinci-resolve-studio`.
- **Edvin Nilsson** for the [FFmpeg Encoder Plugin](https://github.com/EdvinNilsson/ffmpeg_encoder_plugin).
- The Arch Wiki, EndeavourOS forum, and the many users who documented Resolve-on-Linux fixes.

This guide is an independent community effort. It is not affiliated with Blackmagic Design.

---

## License

Documentation and code snippets in this repository are released under the **MIT License**. See [LICENSE](LICENSE).

DaVinci Resolve, Resolve Studio, and Blackmagic Design are trademarks of Blackmagic Design Pty. Ltd. This repository is not endorsed by or affiliated with Blackmagic Design.
