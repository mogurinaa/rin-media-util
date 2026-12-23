# rin-media-util

A small Windows app for downloading YouTube and TikTok videos or sound, checking TikTok video stats, and preparing TikTok uploads.

## Features

- **Downloads** — YouTube and TikTok videos or sound; single videos and YouTube playlists, with a library queue and history.
- **TikTok stats** — check the stats of TikTok videos.
- **Prepare** — prepare a video for TikTok before uploading:
  - **No compression** — patch an MP4/MOV (up to 300 MB) so TikTok keeps the video without re-encoding it.
  - **SDR → HDR10** — convert SDR footage to HDR10 with built-in looks (Natural, Vivid, Boost, HLG), Strength and Fine-tune controls, saved looks, and an optional NVIDIA GPU (NVENC) path for faster encoding.
  - **Real-time preview** of the HDR result while you tune, including side-by-side comparison with the original.
- **Languages** — English and Bahasa Indonesia (chosen in Settings).
- **Themes** — Petals and Silk (new installs start in Silk; saved settings keep their theme).
- **Platform** — Windows 10 and Windows 11.

## Download

Get the latest installer, `rin_<version>_x64-setup.exe`, from the [latest release](../../releases/latest).

- The installer is per-user.
- The app updates itself from the Releases in this repository.
- `latest.json` in a release is the updater manifest, not a file to download manually.

## Automatic updates

When rin opens it checks this repository's Releases for a newer version. A newer version downloads, installs and reopens rin silently, without asking; if the update fails, rin opens the current version. Update packages come from this repository's Releases.

## Requirements

- Windows 10 or Windows 11 (64-bit)
- WebView2 (included on Windows 11; available from Microsoft on Windows 10)
- An internet connection
- Optional: an NVIDIA GPU for faster HDR conversion
- Downloads and video preparation use yt-dlp, FFmpeg and FFprobe; rin locates them on your system and tells you on the loading screen if one is missing or out of date. They are not bundled with the app.

## Disclaimer

rin-media-util is an independent tool. It is not made by, affiliated with, or endorsed by TikTok.
