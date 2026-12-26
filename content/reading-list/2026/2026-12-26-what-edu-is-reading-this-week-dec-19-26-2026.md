---
title: "What Edu is reading this week (December 19 - 26, 2026)"
date: 2026-12-26T07:00:00+01:00
draft: false
slug: 2026-12-26-what-edu-is-reading-this-week-dec-19-26-2026
aliases:
  - /posts/2026-12-26-what-edu-is-reading-this-week-dec-19-26-2026/
categories:
  - Reading
tags:
  - newsletter
  - links
  - tech
  - devops
  - security
  - linux
  - ai
  - networking
  - homelab
  - sdr
  - apple-silicon
  - hardware
  - virtualization
  - emulation
---

Radio and Apple Silicon lead the week: a Mayhem firmware release with DAB+ and weather satellites, a browser flasher and a guide for the ATS Mini, and an early Linux release for the MacBook Neo next to the Aurora beta for M1 to M6 Macs. The rest goes from Claude Opus 5.6 and the economics of open models to a NetBSD virtualization host and the Redis GitHub breach.

## AI, Models & Agents

* [**Introducing Claude Opus 5.6 and Claude Sonnet 5.6**](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) - Anthropic's new models at the same prices as before: Opus 5.6 improves on vision and spatial awareness (simulations, visualizations, front-end work, reading charts and documents, 3D models), Sonnet 5.6 becomes the default model on the free plan, and paid usage limits go up to 2x from December 21 to January 3.
* [**Introducing Google Antigravity on Android and iOS**](https://antigravity.google/blog/antigravity-mobile/) - Google's agent platform arrives as a native mobile app: start tasks on a paired machine or in Google-managed remote environments, watch live app and browser previews, and steer agents from the phone while heavier builds stay on a workstation.
* [**erfanzar/inferrax**](https://github.com/erfanzar/inferrax) - A Rust and Metal 4.1 inference engine and OpenAI/Anthropic-compatible server for Apple Silicon that reads MLX SafeTensors and Hugging Face repos with no Python, MLX runtime or llama.cpp, running 95B-A7B MoE checkpoints in about 23 GiB of unified memory (benchmarked on an M5 Max, macOS only, inference only).
* [**We are entering the software singularity**](https://borischerny.com/ai/2026/12/21/software-singularity.html) - Boris Cherny splits programming into three eras, machine code and assembly (1948 to 1957), high level languages (1957 to 2024) and prompting AI (2024 to today), using lines of code as a proxy for the friction between what a person wants and what the machine does.
* [**AI open model economics cause Anthropic to capture market**](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) - A cost comparison that puts the 10 dollar OpenCode Go plan at about 100 dollars of DeepSeek API usage and 3.5x cheaper per request than Claude Pro, with DeepSeek holding 3 of the top 5 models in OpenRouter's usage rankings, and reads Anthropic's lobbying for waiting periods and power to block training runs as regulatory capture.

## Security & Supply Chain

* [**Redis Confirms GitHub Breach: Hijacked Accounts Hit Signing Key**](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) - Redis says stolen GitHub credentials for two engineers' accounts pushed 27 commits across at least 9 public repositories (RediSearch, RedisJSON and RedisTimeSeries among them), one probe and 26 secret-dumping workflows. One compromised build environment held the private key that signs the Redis APT repository, and Redis disabled GitHub Actions across 208 repositories while it investigated.
* [**CockroachDB Moves to Private Source Code Development**](https://www.cockroachlabs.com/blog/source-code-protection/) - Peter Mattis explains why future CockroachDB and Pebble source code will be developed privately: LLMs can surface implementation details at scale, so vulnerabilities in public code can be found and exploited faster than fixes ship. Licensing and open source contributions continue.
* [**We're probably looking at the end of running "stable versions"**](https://utcc.utoronto.ca/~cks/space/blog/sysadmin/StableVersionsLikelyNoMore) - Chris Siebenmann on why stable branches may not survive: upstream FOSS maintainers, flooded with security reports and short of time and money, are dropping everything except current versions, leaving distributions and sysadmins to move closer to a rolling release model and accept more breakage.

## Linux, BSD & Virtualization

* [**Aurora Silicon**](https://aurorasilicon.org/) / [**Linux on Apple Silicon M1-M6 (Hacker News)**](https://news.ycombinator.com/item?id=51006486) - An open source platform bringing Linux to Apple Silicon Macs from M1 to M6, with installers for Omarchy (its flagship), Fedora, Arch Linux ARM, Debian, NixOS and an Ubuntu-based edition, and Windows drivers still in development. The Hacker News thread, 875 points and 736 comments, argues over how complete the support really is per device.
* [**Hello World, Hello Neo ft. Linux**](https://aurorasilicon.org/blog/hello-neo/) - The early Linux release for the MacBook Neo from the Aurora Silicon and Omarchy Mac teams: Vulkan 1.4 and OpenGL 4.6 drivers, webcam, Wi-Fi and Bluetooth via a fullmac MediaTek driver, Touch ID working alongside macOS, hardware AV1 and ProRes video, deep sleep at about 0.05 W, and native 4 KiB userspace processes on a 16 KiB kernel for M1 and M2.
* [**The NetBSD Underneath: Xen, NVMM and ZFS**](https://it-notes.dragas.net/2026/12/21/the-netbsd-underneath/) - Running virtual machines on NetBSD: the NVMM accelerator that lets QEMU run on a normal NetBSD kernel without giving the machine a new job or a reboot, Xen 4.20 as dom0 for those who want the older setup, and ZFS underneath, from a consultant who has kept NetBSD Xen servers running since 2010.
* [**Guix deployed on Top-500 supercomputer Adastra**](https://hpc.guix.info/blog/2026/12/guix-deployed-on-top-500-supercomputer-adastra/) - Guix has been running on Adastra, CINES' 100 PFlop/s supercomputer that ranked 10th in the Top-500 in 2022, after months of work on operator requirements such as never running guix-daemon as root.
* [**Keynote: Linux in the Land of LLMs - Greg Kroah-Hartman**](https://www.youtube.com/watch?v=YGoV73qx12c) - A Linux Foundation conference keynote from Greg Kroah-Hartman, Linux kernel maintainer and fellow, on Linux in the age of large language models.
* [**Release v5.0.8 · utmapp/UTM**](https://github.com/utmapp/UTM/releases/tag/v5.0.8) - DirectX graphics for Windows 11 guests on macOS (still experimental), Vulkan 1.3 for Linux guests via VirtIO Venus, snapshots on macOS and iOS 26, USB passthrough and Secure Boot for Linux on macOS 27, and an iPhone Duo mode that turns the bottom half of a foldable phone into a keyboard or touchpad.

## Infrastructure & Homelab

* [**Doco-CD Documentation**](https://doco.cd/latest/) - Docker Compose Continuous Deployment: a lightweight GitOps tool that deploys and updates Compose projects and Swarm stacks from webhooks or polling when a change is pushed to a Git repository, pitched as a simple Portainer or ArgoCD alternative for Docker, with SOPS secret handling, OCI artifacts, sync windows and Prometheus metrics.
* [**OpenWrt 25.12.7 - Service Release**](https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000092.html) - The seventh service release of OpenWrt 25.12 fixes a critical uhttpd vulnerability that lets anyone who can reach the web interface run commands as root without authentication, plus bugs in dnsmasq, odhcpd, busybox, hostapd and procd. Updating is strongly recommended.

## SDR, Radio & Hardware

* [**Mayhem firmware v3.0.0**](https://github.com/portapack-mayhem/mayhem-firmware/releases/tag/v3.0.0) / [**Release discussion**](https://www.reddit.com/r/hackrf/comments/1yryxua/portapack_mayhem_firmware_v300_is_out_over_30_new/) - The v3.0.0 release for the HackRF and PortaPack H1/H2/H4/H4M: over 30 new applications, Stereo FM and RDS, DAB+, Meteor-M LRPT weather satellite imaging, FT8 and WSPR decoding, cellular, Wi-Fi, ANT+, TETRA, VDL2 and Drone Remote ID receivers, HackRF Pro (PRALINE) stability and SD-over-USB fixes, app search, and 200+ improvements and bug fixes since v2.4.0.
* [**isaacgerg/OpenSpyServer**](https://github.com/isaacgerg/OpenSpyServer) - A drop-in open source replacement for SpyServer that streams the full IQ band of an Airspy HF+ (also RTL-SDR, SDRplay RSP and ADALM-PLUTO) over the network with more efficient streaming protocols, a web interface and client management tools, so a Raspberry Pi on Wi-Fi can send the whole band without dropping samples.
* [**ATS Mini Berndt Web Flasher**](https://ats-mini-berndt-web-flasher.netlify.app/) / [**Documentation**](https://ats-mini-berndt-web-flasher.netlify.app/documentation/) - An unofficial browser installer for H. J. Berndt's firmware on the ATS Mini receiver (ESP32-S3 with an SI4732 or SI4735): it fetches an unmodified copy of the file, checks its size and SHA-256 before writing, backs up and restores the radio, and can flash from Chrome on an Android phone over a USB-C OTG adapter.
* [**ATS Mini V4 with H. J. Berndt Firmware**](https://valentinvieriu.github.io/wellenplan/receivers/ats-mini-berndt/) - Wellenplan's guide to the pocket radio with that firmware: FM, medium wave, shortwave and amateur bands, a scan that finds stations on a band by itself, names for shortwave frequencies, radio signals turned into text, and files shared with a computer.
* [**Radio basics**](https://valentinvieriu.github.io/wellenplan/learn/radio-basics) - Wellenplan's radio basics page has moved to Learn radio, a course of six short lessons: frequency and bands, modes and filters, day, night and the sun, signal and noise, your antenna, and finding a station, with no physics needed.
* [**Open UV-5R Mini Flasher**](https://megathelegend.github.io/Open-UV5R-Mini/flash.html) - A browser flasher for open firmware on the UV-5R Mini: pick the radio, the apps and the features, build the firmware in the page (the compiler runs locally and nothing is uploaded) and write it over a K1 programming cable. The project warns the firmware is still being written and has run on exactly one radio.

## Software, Fun & Gaming

* [**darktable 5.8.0 released**](https://www.darktable.org/2026/12/darktable-5.8.0-released/) - The new feature release since 5.6: a spektrafilm-based tone mapper for analog film simulation with grain, halation and diffusion, automatic alignment of exposure brackets in merge HDR, a darktable-mcp server that lets an AI agent drive the raw pipeline over the Model Context Protocol, printing on Windows, and wide gamut and HDR display in the darkroom on Wayland and macOS.
* [**The Shellvetica Font Operating System**](https://eieio.games/shellvetica/) - A portable Unix-like operating system that runs inside a TrueType font, distributed entirely as a font file with no JavaScript on the page: cut, grep and ed, Unix conventions for file and directory permissions, and commands typed into your text editor.
* [**Install Gran Turismo PSP Career**](https://memetrix.github.io/gran-turismo-psp-career/) - A browser installer for Gran Turismo PSP Career 1.2, a career mode patch for the original GT PSP: pick your own USA (1.00 or 2.00) or European ISO, patching happens on your device with no upload, and you save the finished ISO for PPSSPP or a PSP. The European version carries the career in all eight disc languages.
