---
title: "What Edu is reading this week (Nov 29 - Dec 5, 2026)"
date: 2026-12-05T07:00:00+01:00
draft: false
slug: 2026-12-05-what-edu-is-reading-this-week-nov-29-dec-5-2026
aliases:
  - /posts/2026-12-05-what-edu-is-reading-this-week-nov-29-dec-5-2026/
categories:
  - Reading
tags:
  - newsletter
  - links
  - tech
  - security
  - privacy
  - linux
  - nixos
  - ai
  - networking
  - gaming
  - retro
---

The NSA told national security systems to move to post-quantum cryptography immediately, and Chrome put a date on retiring P-256 CA keys. Under that, a one-byte stack overwrite in the SCSI core turned a USB stick into root, NixOS 26.11 and Omarchy 4.6 shipped, and Hetzner opened an EU-hosted inference API for open models.

## Security & Privacy

* [**usb2shell: Root on Linux from a USB Plug-In (CVE-2026-98232)**](https://usb2shell.com/) - A stack out-of-bounds bug in the Linux SCSI core, in scsi_cdl_enable(), reached while the kernel scans a newly connected USB storage device: it can read up to 64 bytes of kernel stack and overwrite one byte, which Drivesec turned into root command execution on a stock Debian kernel with KASLR. Linux 6.5 and later, fixed in 6.6.158, 6.12.112, 6.18.54, 7.2.8 and 7.3, and the only requirement is brief physical access to a USB port.

* [**NSA advises immediate transition to post-quantum cryptography**](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) / [**What to Make of the NSA Advisory**](https://words.filippo.io/nsa-advisory/) - The NSA advisory tells National Security Systems owners, operators and vendors to accelerate the move to PQC. Filippo Valsorda reads between the lines: 256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are likely broken or significantly weaker than assumed, RSA and P-384 are at best a stopgap, and ML-DSA and ML-KEM are what to migrate to, sooner than planned.

* [**Keeping HTTPS Connections Safe in Chrome**](https://blog.google/security/keeping-https-connections-safe-in-chrome/) - From March 15, 2027 Chrome intends to stop trusting CA keys that use ECDSA P-256, showing a full-page interstitial to sites whose certificate chain contains one, so operators need a certificate issued by a CA that does not use P-256 and ideally meets CNSA 1.0. The post also recommends hybrid X25519MLKEM768 key agreement and points at Merkle Tree Certificates for post-quantum authentication.

* [**Backblaze explains why it's sharing customer information with advertisers**](https://arstechnica.com/information-technology/2026/11/backblaze-explains-why-its-sharing-customer-information-with-advertisers/) - Backblaze's new privacy policy, in force since December 1, lists identifiers, commercial information, network activity and geolocation as general personal information shared with advertising and marketing partners since December 2025, with sensory data named in the same table. The company told Ars that the contents of backup and storage files are not shared with advertisers, that the table lists one set of recipients for every category, and that its legal team will review it for clarity.

## AI & Compute

* [**Qwen4 35B-A3B: How to Run Locally**](https://unsloth.ai/docs/models/qwen4) - Unsloth's guide to running Qwen4-35B-A3B on your own hardware: GGUF quantisations, RAM and VRAM requirements, and instructions for llama.cpp, MLX and Unsloth, plus their benchmarks for the model.

* [**Dario Amodei: We Must Pace the Frontier, Part 2**](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) - Anthropic's CEO follows his earlier essay with proposed principles for AI legislation and a list of voluntary commitments he says the company has already taken, arguing that the risks depend on choices made by builders and governments rather than on a fixed probability, and that a race to the top on safety is possible.

* [**AI Inference API hosted in the EU**](https://www.hetzner.com/ai/inference-api/) - Hetzner now sells inference on open-weight models through an OpenAI-compatible API, running in its own EU datacenters with zero data retention, no training on prompts, prompt caching, per-token pricing and a usage limit you set yourself.

* [**Nvidia Partners With SpaceX To Launch Datacenters Into Space**](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) - At GTC DC, Nvidia showed Kyber Galaxy, a space-qualified cut-down Vera Rubin rack built with SpaceX: 72 Rubin GPUs and 32 Vera CPUs, about a third of the NVL72's size and with the same density, linked over NVLink and NVSwitch and due to launch next year. The pitch is unlimited solar power and room to scale while terrestrial datacenters meet local opposition.

## Linux & Systems

* [**NixOS 26.11 released**](https://nixos.org/blog/announcements/2026/nixos-2611/) - NixOS 26.11 "Zokor" comes from 3348 contributors and 73910 commits, with 8486 new packages, 23965 updated, 3098 removed and 135 new modules. It gets fixes and security updates until June 2027, and 26.05 goes end-of-life on December 31.

* [**NixOS specialisations**](https://nobe4.fr/posts/nixos-specialisations/) - nobe4 keeps two roles on one machine, a plain setup and a VPN-locked one, using specialisations: each variant is built alongside the parent configuration, appears in the boot menu and can be switched on a running system without a rebuild or a reboot.

* [**Nixorium**](https://github.com/giovantenne/nixorium) - Manages a room of NixOS PCs from a single controller: one private repository describes computers, accounts, software and the student desktop, the controller keeps a signed package cache and installs and updates every machine over the local network, so student PCs need no internet of their own and return to a clean desktop at every boot. Community edition is free, with an optional paid assistant.

* [**Omarchy 4.6 runs local models, Fortnite, RTX Sparks, Snapdragons, China**](https://omarchy.org/news/2026/12/omarchy-4-6/) - Omarchy 4.6 lets coding agents run on a model that lives on your own machine or on another box on the tailnet, set up from the agents panel. It also adds a bootloader that makes Secure Boot possible, Fortnite compatibility, ARM images for RTX Spark and DGX Spark, a Snapdragon build, new apps and a dock, from over 1000 pull requests in four weeks.

* [**nvdriver**](https://github.com/QuixiAI/nvdriver) - A clean-room, no_std Rust Linux kernel driver for NVIDIA GPUs that aims to be a drop-in replacement for the proprietary one: stock libcuda, NVML, Vulkan and OpenGL userspace, Maxwell through Rubin, and features the closed driver locks away, such as V100 HBM2 clocks. The status table is honest that on a GP107 laptop the GPU is still blocked by the driver.

* [**Announcing openSUSE Tumbleweed project**](https://lists.opensuse.org/archives/list/project@lists.opensuse.org/thread/NNRPP2KJ6TJ3QLLYJC2E62JADHT5GWMY/) - The mailing list post from November 2010 where Greg Kroah-Hartman proposed Tumbleweed: a repository with the latest stable versions of packages on top of openSUSE, after years of discussion, on the argument that it was time to stop talking and build it.

## Homelab, Storage & Networking

* [**Garage v2.6.0 released with web admin, v1.x EoL and other news**](https://garagehq.deuxfleurs.fr/blog/2026-11-webadmin-release/) - Garage 2.6.0 ships the web administration UI funded by NLnet, with cluster monitoring, layout configuration and bucket and key management over the admin API. The same post publishes an official Helm chart repository (charts 0.10.7), marks v1.x end-of-life with v1.3.1 from January 2026 as the last release, opens a v3.0.0 beta and previews S3 versioning.

* [**Kiosk Satellite for Home Assistant**](https://kiosksatellite.com/) - Turns any Android device into a dedicated Home Assistant kiosk: on-device wake word through Voice Satellite, with openWakeWord and microWakeWord models and two wake words feeding two Assist pipelines, Music Assistant playback kept in sync across rooms over Sendspin, and photo screensavers. Open source and free for personal use.

* [**Mesh coverage calculator**](https://meshcoveragecalculator.lalala.ing/) - A browser tool for planning mesh radio coverage: draw a polygon, choose Meshtastic/LoRa, Wi-Fi 2.4 GHz or Wi-Fi HaLow, set antenna patterns, sector gain, node and client heights, and get a heatmap with link profiles and CSV or GeoJSON export. It computes free-space loss with ITU-R P.526 diffraction over buildings, and estimates airtime and voice call capacity.

## Games & Ports

* [**Easy Anti-Cheat for Linux v2 Brings Fortnite to Linux in Beta**](https://onlineservices.epicgames.com/news/eac-linux-v2-brings-fortnite-to-linux-in-beta) - The Windows build of Fortnite now runs on Linux through Proton, thanks to Easy Anti-Cheat for Linux v2 and feedback from Bazzite, CachyOS, Fedora, Nobara, Omarchy and Ubuntu. It needs Secure Boot features that Steam Deck and Steam Machine do not support yet, and does not install a kernel-level driver.

* [**albw-native**](https://github.com/spacestate1/albw-native) - A native Linux port of The Legend of Zelda: A Link Between Worlds built from decompiled 3DS code, with the game logic running as real C and graphics, sound, input and files rewritten on SDL3 and OpenGL. No emulator and no game data: you supply your own decrypted European ROM, and it is playable through large parts of the story while still a work in progress.

## Retro, Design & Everyday Tools

* [**An interactive reading of the leaked Windows XP source code**](https://lr0.org/blog/p/winxp/) - A long look inside the leaked Windows source: the unshipped FEATURE_STARTPAGE full-screen Start page, kept off by a FaultID registry value the comments call a decoy, the Candy theme from 2000 that looks a lot like early Aqua, and demos ported to JavaScript that run the original code.

* [**Zen of Palm (2003)**](https://aresluna.org/ui-style-guides/Palm%20OS/Zen%20of%20Palm%20(2003).pdf) - PalmSource's guide to designing for Palm OS handhelds, and a solid argument against desktop feature parity: handhelds are used in short frequent bursts rather than long sessions, perceived speed matters more than specifications, and piling on features can make the product worse.

* [**Why is the keyboard and cellphone / telephone numbers in a different order?**](https://retrocomputing.stackexchange.com/questions/15611/why-is-the-keyboard-and-cellphone-telephone-numbers-in-a-different-order) - The accepted answer traces computer keyboards back to calculator key layouts, which put 7-8-9 on top and grew out of column adding machines, while the telephone keypad came out of a 1959/60 usability study of average customers who had no calculator habits.

* [**Throne**](https://github.com/throneproj/Throne) - A cross-platform Qt desktop client for sing-box: manages proxy profiles and subscriptions, routes traffic with rule-based profiles, works as a system proxy or in TUN mode, and also runs headless as a service or in a container, controlled with thronectl.

* [**FlowTunes**](https://www.flowtunes.app/) - A browser player with curated music playlists for focus, built around its productivity angle.

* [**Why does Google Chrome keep stopping me from copy-pasting?**](https://www.reddit.com/r/chrome/comments/1xgvfkg/why_does_google_chrome_keep_stopping_me_from/) - A user whose Chrome intermittently refuses to paste asks what causes it: restarting the browser clears the problem, and they are after the reason rather than the workaround.
