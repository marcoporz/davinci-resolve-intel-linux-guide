# DaVinci Resolve Free on Linux: Missing H.264, H.265 and AAC — Legal Workarounds

**Keywords:** DaVinci Resolve free Linux, DaVinci Resolve H.264 missing, DaVinci Resolve H.265 missing, DaVinci Resolve AAC missing, Resolve Linux codecs, DNxHR workflow, ProRes, FFmpeg transcode, HandBrake, VAAPI, Arch Linux, EndeavourOS, Ubuntu, video editing, free video editor.

> **Short answer:** the **free** DaVinci Resolve build for Linux does not include H.264, H.265, or AAC support. This is a licensing limitation, not a bug and not something a codec pack can fix. You can still edit legally by converting your footage to **DNxHR** (or ProRes) with **FFmpeg**, editing in Resolve, exporting a mezzanine file, and converting the final file to H.264/H.265 with FFmpeg or HandBrake.
>
> This guide contains **no cracks, no patched binaries, and no license bypasses**. It documents what the free version can do and how to build a professional, legal workflow around it.

---

## Table of contents

- [What the free Linux version can and cannot do](#what-the-free-linux-version-can-and-cannot-do)
- [Why H.264 and H.265 are missing](#why-h264-and-h265-are-missing)
- [The legal workaround: a mezzanine workflow](#the-legal-workaround-a-mezzanine-workflow)
- [Step 1 — Check your tools](#step-1--check-your-tools)
- [Step 2 — Convert footage to DNxHR or ProRes](#step-2--convert-footage-to-dnxhr-or-prores)
- [Step 3 — Edit in Resolve](#step-3--edit-in-resolve)
- [Step 4 — Export a mezzanine file from Resolve](#step-4--export-a-mezzanine-file-from-resolve)
- [Step 5 — Encode the final H.264/H.265 file](#step-5--encode-the-final-h264h265-file)
- [Hardware acceleration with VAAPI](#hardware-acceleration-with-vaapi)
- [Audio: what to do about AAC](#audio-what-to-do-about-aac)
- [Batch conversion scripts](#batch-conversion-scripts)
- [Free vs Studio on Linux](#free-vs-studio-on-linux)
- [Common myths](#common-myths)
- [FAQ](#faq)
- [Legal note](#legal-note)

---

## What the free Linux version can and cannot do

| Format / feature | Free Linux | Studio Linux |
|---|---|---|
| H.264 decode (MP4, MOV, MKV) | **No** | Yes |
| H.264 encode | **No** | Yes — built in, or via the FFmpeg Encoder Plugin |
| H.265 / HEVC decode and encode | **No** | Yes |
| AAC audio decode/encode | **No** | Yes — via the FFmpeg Encoder Plugin |
| DNxHR / DNxHD | **Yes** | Yes |
| ProRes | Usually yes (depends on build) | Yes |
| Uncompressed, DPX, TIFF, EXR, WAV | **Yes** | Yes |
| OpenCL / GPU acceleration | **Yes** | Yes |
| Third-party IO plugins (`/opt/resolve/IOPlugins`) | **No** | **Yes** |
| Price | Free | One-time license |

The free **Windows and macOS** builds do support H.264/H.265 because those operating systems ship licensed codecs. The **Linux** build does not have that system codec layer, so Blackmagic cannot distribute the same codecs for free.

> If your camera records H.264 or H.265, Resolve Free on Linux will usually show the file but fail to decode it, or refuse to import it at all. Transcoding first is the fix.

---

## Why H.264 and H.265 are missing

H.264 (AVC), H.265 (HEVC), and AAC are covered by patent pools. Distributing an encoder or decoder requires a license. On Windows and macOS, the operating system provides licensed codecs. On Linux there is no equivalent system-wide licensed codec framework, so Blackmagic only includes these codecs in the paid **Studio** build.

This has three practical consequences:

1. **Installing `ffmpeg`, `x264`, `x265`, or a "codec pack" does not add H.264 to Resolve Free.** Resolve does not use system codecs for its media pipeline.
2. **The FFmpeg Encoder Plugin is Studio-only.** It plugs into Resolve's Studio IO plugin API. The free build does not load it.
3. **Cracks and patched binaries are not a solution.** They are illegal, frequently contain malware, break on updates, and are not supported by this guide.

The legal options are:

- Buy DaVinci Resolve Studio (one-time purchase).
- Use a **mezzanine workflow**: transcode to DNxHR/ProRes, edit, export, then encode H.264/H.265 outside Resolve.
- Use a free editor that ships with H.264 support on Linux, such as **Kdenlive** or **Shotcut**, if native H.264 editing is a hard requirement.
- Use the free version on Windows or macOS, where H.264/H.265 are available.

---

## The legal workaround: a mezzanine workflow

A **mezzanine codec** is an intermediate format designed for editing, not delivery. It is usually intraframe, easy to decode, and visually lossless. DNxHR and ProRes are the standard choices.

The workflow looks like this:

```text
Camera H.264/H.265
        |
        |  FFmpeg transcode (once, at import)
        v
DNxHR / ProRes intermediate
        |
        |  Edit, color, audio in Resolve Free
        v
DNxHR / ProRes export
        |
        |  FFmpeg or HandBrake encode (once, at delivery)
        v
H.264 / H.265 MP4 for YouTube, clients, phones
```

This is not a hack. It is the same proxy/mezzanine workflow used in professional post-production. The only difference is that you run the conversion yourself instead of letting Resolve do it.

**Trade-offs:**

- Extra disk space: DNxHR HQ at 1080p is roughly 4–8× larger than H.264.
- Extra time: one transcode at the start and one encode at the end.
- Better editing performance: intraframe media scrubs faster than long-GOP H.264, especially on a laptop CPU.

---

## Step 1 — Check your tools

You need FFmpeg. HandBrake is optional but convenient for final delivery.

### Arch Linux / EndeavourOS

```bash
sudo pacman -S --needed ffmpeg
# Optional:
sudo pacman -S --needed handbrake handbrake-cli
```

### Ubuntu / Debian / Linux Mint

```bash
sudo apt update
sudo apt install ffmpeg
# Optional:
sudo apt install handbrake handbrake-cli
```

### Fedora

```bash
sudo dnf install ffmpeg
# Optional:
sudo dnf install handbrake handbrake-cli
```

Verify:

```bash
ffmpeg -version | head -3
ffmpeg -encoders | grep -E 'libx264|libx265|dnxhd|prores|aac'
```

You should see `libx264`, `libx265`, `dnxhd`, `prores_ks`, and `aac`.

> **Patent note:** FFmpeg itself is free software, but H.264/H.265 encoding may require patent licenses depending on your country and use case. For personal and small-scale use this is generally accepted; for commercial distribution, consult a lawyer. This guide does not provide legal advice.

---

## Step 2 — Convert footage to DNxHR or ProRes

### DNxHR HQ — the safest choice

DNxHR works on every Resolve platform and is well supported by the free Linux build.

```bash
ffmpeg -i input.mp4 \
  -map 0:v:0 -map 0:a? \
  -c:v dnxhd -profile:v dnxhr_hq -pix_fmt yuv422p \
  -c:a pcm_s24le \
  intermediate.mov
```

What the flags do:

- `-map 0:v:0` — take the first video stream.
- `-map 0:a?` — take all audio streams if present.
- `-c:v dnxhd -profile:v dnxhr_hq` — DNxHR HQ, 8-bit 4:2:2.
- `-pix_fmt yuv422p` — required pixel format for DNxHR.
- `-c:a pcm_s24le` — uncompressed 24-bit audio, which Resolve Free can read.

For 4K sources on a slow machine, use **DNxHR SQ** or **DNxHR LB** to save space and CPU:

```bash
# SQ: standard quality
ffmpeg -i input.mp4 -map 0:v:0 -map 0:a? \
  -c:v dnxhd -profile:v dnxhr_sq -pix_fmt yuv422p \
  -c:a pcm_s24le intermediate.mov

# LB: low bandwidth, good for proxies
ffmpeg -i input.mp4 -map 0:v:0 -map 0:a? \
  -c:v dnxhd -profile:v dnxhr_lb -pix_fmt yuv422p \
  -c:a pcm_s16le proxy.mov
```

### ProRes 422 HQ — if your build supports it

```bash
ffmpeg -i input.mp4 \
  -map 0:v:0 -map 0:a? \
  -c:v prores_ks -profile:v 3 -vendor apl0 -pix_fmt yuv422p10le \
  -c:a pcm_s24le \
  intermediate.mov
```

`-profile:v 3` is ProRes 422 HQ. `-vendor apl0` writes the Apple-compatible vendor tag.

> If Resolve Free refuses ProRes on your build, use DNxHR. It is the most portable intermediate on Linux.

### Make a smaller proxy for editing

If your source is 4K and your laptop struggles, edit with 1080p or 720p DNxHR LB proxies and relink to the originals before the final render.

```bash
ffmpeg -i input.mp4 \
  -vf "scale=1280:-2" \
  -c:v dnxhd -profile:v dnxhr_lb -pix_fmt yuv422p \
  -c:a pcm_s16le \
  proxy.mov
```

`scale=1280:-2` keeps the aspect ratio and guarantees an even height, which DNxHR requires.

---

## Step 3 — Edit in Resolve

1. Create a new project.
2. Set the timeline resolution to **1080p** unless you really need 4K.
3. Import the DNxHR/ProRes files, not the original H.264/H.265 files.
4. Edit, color, and mix as usual.
5. Keep the original camera files as a backup; you may need them for a re-conform.

**Tips for 8 GB RAM:**

- Use DNxHR LB proxies for 4K sources.
- Close browsers while editing.
- Enable Render Cache for heavy effects.
- Keep 10–15 GB free on disk for cache and render files.

---

## Step 4 — Export a mezzanine file from Resolve

In the **Deliver** page, choose a format the free build supports:

- **QuickTime → DNxHR** (recommended)
- **QuickTime → ProRes** (if available)
- **MXF → DNxHR**
- **Uncompressed / YUV** (large files, but universally readable)

Choose:

- **Codec:** DNxHR HQ or SQ
- **Audio:** Linear PCM (24-bit if available)
- **Resolution:** match your timeline
- **Frame rate:** match your project

Do **not** try to export H.264 directly; the free Linux build does not offer it.

> If your only deliverable is a single H.264 file, export DNxHR HQ and continue to Step 5. The final file will look identical after encoding.

---

## Step 5 — Encode the final H.264/H.265 file

### H.264 with x264 (best quality per bit)

```bash
ffmpeg -i resolve_export.mov \
  -c:v libx264 -preset slow -crf 18 \
  -pix_fmt yuv420p -movflags +faststart \
  -c:a aac -b:a 192k \
  final.mp4
```

- `-crf 18` — visually lossless for most content. Use `20` for smaller files, `16` for masters.
- `-preset slow` — better compression, slower encode. Use `medium` on a slow laptop.
- `-pix_fmt yuv420p` — maximum compatibility with phones, TVs, and browsers.
- `-movflags +faststart` — moves the index to the start for web streaming.
- `-c:a aac -b:a 192k` — AAC audio, which the free Linux build cannot write itself.

### H.265 / HEVC

```bash
ffmpeg -i resolve_export.mov \
  -c:v libx265 -preset medium -crf 22 \
  -pix_fmt yuv420p -tag:v hvc1 -movflags +faststart \
  -c:a aac -b:a 192k \
  final_hevc.mp4
```

- `-crf 22` — roughly equivalent to x264 CRF 18–20 in perceived quality.
- `-tag:v hvc1` — improves compatibility with Apple devices and some TVs.

### HandBrake (GUI or CLI)

HandBrake is a friendly wrapper around FFmpeg. It is a good choice if you do not want to memorize flags.

**GUI:** open the DNxHR export, choose the **H.264** or **H.265** encoder, set **Quality** to 18–22, and start.

**CLI:**

```bash
HandBrakeCLI -i resolve_export.mov -o final.mp4 \
  -e x264 -q 20 -B 192 -E av_aac
```

For H.265:

```bash
HandBrakeCLI -i resolve_export.mov -o final_hevc.mp4 \
  -e x265 -q 22 -B 192 -E av_aac
```

---

## Hardware acceleration with VAAPI

If you have an Intel or AMD GPU, FFmpeg can use **VAAPI** to encode H.264/H.265 much faster than the CPU. Quality is slightly lower than x264/x265 at the same bitrate, so use a lower QP value for a good result.

### Check support

```bash
sudo pacman -S --needed libva-utils   # Arch
vainfo | grep -E 'Driver version|VAProfileH264|VAProfileHEVC|VAEntrypointEncSlice'
```

You want to see `VAEntrypointEncSlice` for H.264 and/or HEVC.

### H.264 VAAPI

```bash
ffmpeg -vaapi_device /dev/dri/renderD128 \
  -i resolve_export.mov \
  -vf 'format=nv12,hwupload' \
  -c:v h264_vaapi -qp 20 \
  -c:a aac -b:a 192k \
  final.mp4
```

### H.265 VAAPI

```bash
ffmpeg -vaapi_device /dev/dri/renderD128 \
  -i resolve_export.mov \
  -vf 'format=nv12,hwupload' \
  -c:v hevc_vaapi -qp 24 \
  -c:a aac -b:a 192k \
  final_hevc.mp4
```

### Hardware decode while transcoding to DNxHR

This speeds up the import step on Intel GPUs:

```bash
ffmpeg -hwaccel vaapi -hwaccel_device /dev/dri/renderD128 \
  -i input.mp4 \
  -c:v dnxhd -profile:v dnxhr_hq -pix_fmt yuv422p \
  -c:a pcm_s24le \
  intermediate.mov
```

If VAAPI fails, remove `-hwaccel vaapi` and let FFmpeg decode on the CPU. It is slower but always works.

> On Intel Gen9 (HD 520, HD 620, etc.), H.264 VAAPI encoding is 8-bit 4:2:0 only. Do not try 10-bit H.264.

---

## Audio: what to do about AAC

The free Linux build cannot decode or encode AAC. This affects:

- Camera files with AAC audio.
- MP4/MOV files with AAC audio.
- Direct AAC export from Resolve.

**Solution:** use **PCM/WAV** at every intermediate step, and encode AAC only in the final FFmpeg/HandBrake pass.

- When transcoding to DNxHR/ProRes, use `-c:a pcm_s24le` or `-c:a pcm_s16le`.
- In Resolve, export **Linear PCM** audio.
- In the final FFmpeg command, use `-c:a aac -b:a 192k` (or `-b:a 320k` for music).

If a source has no audio, `-map 0:a?` and `-c:a pcm_s24le` are harmless; FFmpeg simply writes a video-only file.

> Do not use MP3 as an intermediate. Resolve Free on Linux may not decode it either. PCM is universal.

---

## Batch conversion scripts

### Convert a folder of H.264/H.265 files to DNxHR HQ

```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p intermediates

for f in *.mp4 *.mov *.mkv *.m4v; do
  [ -e "$f" ] || continue
  out="intermediates/${f%.*}.mov"
  echo "Converting: $f"
  ffmpeg -n -i "$f" \
    -map 0:v:0 -map 0:a? \
    -c:v dnxhd -profile:v dnxhr_hq -pix_fmt yuv422p \
    -c:a pcm_s24le \
    "$out"
done
```

Save it as `to-dnxhr.sh`, then:

```bash
chmod +x to-dnxhr.sh
./to-dnxhr.sh
```

### Convert a folder of Resolve exports to H.264

```bash
#!/usr/bin/env bash
set -euo pipefail

mkdir -p delivery

for f in exports/*.mov; do
  [ -e "$f" ] || continue
  out="delivery/$(basename "${f%.*}").mp4"
  echo "Encoding: $f"
  ffmpeg -n -i "$f" \
    -c:v libx264 -preset slow -crf 18 \
    -pix_fmt yuv420p -movflags +faststart \
    -c:a aac -b:a 192k \
    "$out"
done
```

---

## Free vs Studio on Linux

| | Free Linux | Studio Linux |
|---|---|---|
| H.264/H.265 import | No | Yes |
| H.264/H.265 export | No | Yes |
| AAC audio | No | Yes (FFmpeg plugin) |
| DNxHR / ProRes | Yes | Yes |
| Third-party IO plugins | No | Yes |
| FFmpeg Encoder Plugin | **No** | **Yes** |
| GPU acceleration | Yes (OpenCL) | Yes (OpenCL) |
| Neural Engine / AI features | Limited | Full |
| Noise reduction, film grain, etc. | Limited | Full |
| Price | Free | One-time purchase |

**If you need native H.264/H.265 editing on Linux, Studio is the supported path.** The FFmpeg Encoder Plugin then adds H.264, H.265, AV1, and AAC to the Deliver page. See the main guide:

**[README.md](README.md)** — full install and configuration guide for Resolve Studio on Arch Linux / EndeavourOS with an Intel iGPU.

---

## Common myths

### "Install `ubuntu-restricted-extras` or a codec pack"

No. Resolve Free does not use system codecs for its media pipeline. The codec support is compiled into the application and licensed per build.

### "Copy the Windows DLLs into the Linux install"

No. They are Windows binaries. They will not load, and redistributing them may violate the license.

### "Use the FFmpeg Encoder Plugin with the free version"

No. The plugin uses Resolve Studio's IO plugin API. The free build does not load it. The plugin's own documentation targets Studio.

### "Crack it / patch the license check"

No. This is illegal, unsafe, and outside the scope of this guide. Buy Studio if you need Studio features.

### "Transcoding is a hack"

No. Mezzanine transcoding is a standard post-production workflow. The only difference is that you run it manually.

---

## FAQ

### Can I edit H.264 directly in Resolve Free on Linux?

No. You must transcode to DNxHR or ProRes first, or use a different editor.

### Can I export H.264 from Resolve Free on Linux?

No. Export DNxHR/ProRes and encode with FFmpeg or HandBrake.

### Will transcoding reduce quality?

DNxHR HQ and ProRes 422 HQ are visually lossless for normal grading. The final H.264 encode is the only lossy step, and it is the same step Resolve would perform internally.

### How much disk space do I need?

DNxHR HQ at 1080p is roughly 100–200 GB per hour depending on frame rate and content. DNxHR LB is much smaller. Budget at least 2–3× your source size.

### Can I use the free version on Windows instead?

Yes. The free Windows and macOS builds include H.264/H.265 because the OS provides licensed codecs. If you have a Windows machine, that may be simpler than the Linux transcode workflow.

### Is the FFmpeg plugin legal?

The plugin itself is GPL-3.0-or-later. H.264/H.265 patent licensing is a separate matter. For personal use this is generally accepted; for commercial distribution, consult a lawyer.

### Does Resolve Free support ProRes on Linux?

It depends on the build. DNxHR is the safest cross-platform intermediate. If ProRes import/export works for you, it is fine to use it.

### Can I use Kdenlive or Shotcut instead?

Yes. Both are free, open-source editors with native H.264/H.265 support on Linux. They are good alternatives if you do not need Resolve's color and Fairlight tools.

### Is 8 GB RAM enough for this workflow?

Yes, with DNxHR LB proxies and a 1080p timeline. Native 4K H.264 editing is not realistic on 8 GB, even in Studio.

---

## Legal note

This guide is for **legal** workflows only. It does not provide, link to, or endorse:

- cracked or patched versions of DaVinci Resolve;
- license key generators or activation bypasses;
- redistributed codec binaries that violate a license;
- methods for unlocking Studio-only features in the free version.

DaVinci Resolve and DaVinci Resolve Studio are trademarks of Blackmagic Design Pty. Ltd. This guide is an independent community document and is not affiliated with or endorsed by Blackmagic Design.

If you need Studio codecs, **buy Studio**. It is a one-time purchase and supports the developers.

---

## Related guide

- **[README.md](README.md)** — DaVinci Resolve Studio 21 on Arch Linux / EndeavourOS with an Intel HD 520: Rusticl OpenCL, Wayland, AUR install, license, Extras, and the FFmpeg Encoder Plugin for H.264 export.

---

*Last updated: December 2026.*
