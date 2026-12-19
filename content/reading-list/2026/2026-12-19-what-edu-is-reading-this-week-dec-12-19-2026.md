---
title: "What Edu is reading this week (Dec 12 - 19, 2026)"
date: 2026-12-19T07:00:00+01:00
draft: false
slug: 2026-12-19-what-edu-is-reading-this-week-dec-12-19-2026
aliases:
  - /posts/2026-12-19-what-edu-is-reading-this-week-dec-12-19-2026/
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
  - kubernetes
  - networking
  - homelab
  - sdr
  - emulation
---

Security took most of the week: a kTLS bug that gives root on every Linux kernel since 2018, HDCP keys found in monitor firmware, and a free post-quantum certificate authority opening experimental services. The rest runs from the Kubernetes 1.38 release notes to desktop agents that drive your machine and an LTE phone built on a five dollar ESP32.

## AI, Models & Desktop Agents

* [**Mistral 5. Nano and Flash**](https://mistral.ai/news/mistral-5/) - The NemoChonks, as Mistral calls them: Nano at 95B parameters with 7B active, small enough to run on a single Hopper GPU, and Flash at 422B with 24B active and 40.4 on the Artificial Analysis Intelligence Index. Both are previews under an open-weight licence, trained with NVIDIA and the Nemotron Coalition.

* [**Meet Skydive**](https://openai.com/index/meet-skydive/) - OpenAI's interface for letting ChatGPT see and operate your Mac by voice or typing, which it says runs over 10x faster than its earlier computer use feature and lets you watch the work and redirect it as it goes. An update on the page notes it is also available in the Windows desktop app.

* [**Opensky**](https://github.com/saadkamal/opensky) - An open-source desktop agent for macOS, Windows and Linux that opens apps, points at buttons, clicks, scrolls and types from voice or text, signing in with a ChatGPT plan, your own API key or a local model.

* [**divemakeup**](https://github.com/web-casa/divemakeup) - A Go alternative to Skydive, around 30 MB, for macOS 14+, Windows and Linux, with real-time voice, click-through screen annotation, read-only by default, bring-your-own-key providers and an MCP server.

* [**Hermes Mobile App for iOS and Android**](https://hermesagent.com/mobile) - Nous Research's official Hermes app is live on the App Store and Google Play, with routines you set up by asking, the machines you already run and a choice of model providers.

## Kubernetes & Infrastructure

* [**Kubernetes v1.38: The Lotus of the Heart**](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/) - 69 enhancements, 12 graduating to Stable, 28 to Beta and 29 entering Alpha. The release team's highlights include pod-level resources and in-place pod-level resize going Stable, partitionable devices in Dynamic Resource Allocation going Stable, and WebSocket streaming in kubectl.

* [**rothgar/k8s-distros-benchmarks**](https://github.com/rothgar/k8s-distros-benchmarks) - Seven Kubernetes distributions on identical 2 vCPU / 4 GB / 20 GB VMs with each one's own defaults. Talos is the lightest node (least memory, a third of the disk space, about half of kubeadm's disk I/O), kubeadm uses the least CPU and k3s gets pods ready fastest, while RKE2 and Canonical cost around 55% more memory and twice the disk I/O.

* [**I measured what EKS, AKS and GKE each install in a new cluster**](https://www.reddit.com/r/kubernetes/comments/1yl3jm0/i_measured_what_eks_aks_and_gke_each_install_in_a/) - A count of what each managed Kubernetes service puts in a fresh cluster before you deploy anything: about 100 objects on EKS, 130 on AKS and more than 400 on GKE. The author needed the numbers to build an open-source CLI for moving clusters between clouds.

* [**HeimdallOS: a community-governed fork of Talos Linux**](https://heimdallos.github.io/) - A fork made after Yardi acquired Sidero Labs in September 2026, staying compatible with the Talos API so machine configurations and talosctl keep working, with an open roadmap, decisions in public meetings and reports from every release.

* [**Topology-Aware GPU scheduling with KAI Scheduler**](https://hrittikhere.com/posts/kubernetes-topology-aware-scheduling-kai) - How topology-aware placement and gang scheduling stop a distributed training job from being split across regions: the whole job either fits inside one region, zone or rack or stays pending, which is what makes NVLink and InfiniBand placement worth having.

## Linux, BSD & Systems

* [**FreeBSD 15.2-RELEASE Release Notes**](https://www.freebsd.org/releases/15.2R/relnotes/) - Everything that changed since 15.1 in one document: security advisories and errata, userland and kernel changes, devices and drivers, storage, networking, virtualization support and packaging.

* [**X.Org Server 26.1 Released As First Major Version In Five Years**](https://www.phoronix.com/news/X.Org-Server-26.1) - The first major xorg-server release in five years, following the XWayland 26.1 release the same day and a run of maintenance releases for the other X.Org components. Release candidates started in August, with Oracle's Alan Coopersmith leading the work to ship it.

* [**Even old CPUs are fast. Stop assuming cryptography is expensive**](https://xpil.eu/even-old-cpus-are-fast-stop-assuming-cryptography-is-expensive/) - A reply to a post about modern CPUs and cryptographic advice from 2015: the author benchmarks a pair of Xeon Gold 6134s in an almost ancient workstation under his desk to work out how modern a CPU really has to be before the cost of strong cryptography stops being an argument.

* [**The Apparent End Of The Road For Oracle VirtualBox**](https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End) / [**Former VirtualBox Developers Looking At Creating A Fork**](https://www.phoronix.com/news/VirtualBox-Fork-Likely) - Phoronix notes that VirtualBox has been living on point releases in the 7.2 series, with KVM and better GPU support in the open-source virtualization stack removing its old advantages. Days later, former members of the VirtualBox team posted on GitHub that they are looking at a fork so the software does not perish.

* [**open-iov-rs**](https://github.com/luke/open-iov-rs) - A Rust vGPU for NVIDIA cards on Linux vfio-mdev that carves the GPU's VRAM into 2 MiB-aligned slices and runs unmodified Linux and Windows guest drivers, with a Verus-verified isolation core and Kani checks on the unsafe ABI. Verified on an RTX 2080 SUPER, a 3090 and a 5090.

* [**PureDarwin 2026.12: A Fresh Start**](https://puredarwin.org/news/PureDarwin-2026-12-A-Fresh-Start.html) - The release that 20.5.0 never became: PureDarwin is now based on Apple's current XNU release and reports itself as Darwin 25.5, the kernel behind macOS 26.5, with an fbsdkpi layer for running FreeBSD drivers on XNU.

## Security & Cryptography

* [**CVE-2026-145930 "Dirty Wrap": Linux privilege escalation on every kernel from v4.20 (2018) to v7.4-rc6**](https://seclists.org/oss-sec/2026/q4/1214) - A bug in kTLS that lets any unprivileged user overwrite the page cache of a file they can read and escalate to root, confirmed against six major distributions in their default configuration. Fixes shipped to all stable branches on December 14; from a container the worst case is host root, and Ubuntu 22.04, 24.04 and SLES 16.1 on AWS load the module at boot or login.

* [**We are providing an update on the HCP Terraform environment (previously known as Terraform Cloud, Terraform SaaS)**](https://status.hashicorp.com/incidents/01M9W3KK98B4ENHPNQQ8FFCM7A) - Malicious activity in HashiCorp's internal CI systems on December 5 exposed automation credentials, and potential malicious use of customer API tokens in a small subset of organizations led HashiCorp to suspend HCP Terraform. The investigation found no evidence customer data was accessed; service is restored with auto-apply turned off, credentials and keys rotated, and audit log retention extended back to November 26.

* [**Breaking HDCP 2.x -- Part 1: Keys in the Firmware**](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html) - An AI agent turned up an HDCP 2.x receiver certificate and private key in a public monitor firmware update, and the leak grew to 12 receiver identities across 303 models from 31 brands. The author confirmed retail Pixio and Samsung monitors use leaked identities in the HDCP handshake, recovered LC128 by exploiting a OnePlus 7 Pro TEE, and built a receiver on a ZCU104 board that decrypted protected HDMI video.

* [**Magnolia, a free post-quantum CA operated in Europe**](https://blog.magnolia-ca.eu/hello/) - Geomys is building a public post-quantum certification authority that will issue Merkle Tree Certificates through ACME, with no separate sign-up and certificates free forever. Experimental services are already open to ACME client and TLS stack developers, and the certificates can be tried in Chrome Canary.

* [**Cryptography for normies**](https://www.theverge.com/tech/1053594/explainer-cryptography-terms-elliptic-curve-post-quantum-ai) - The Verge's crash course on the terms behind the recent panic: symmetric versus asymmetric cryptography, why the reported findings point at asymmetric algorithms, what elliptic curves have to do with it and where post-quantum fits.

* [**uc.surf**](https://uc.surf/) - Ugur Celik's independent security research site, run with specialised AI agents: bugs are reproduced in isolated local builds, then sent to maintainers as private disclosures and upstream fix PRs. The public counters list 188 findings, 115 advisories and 1,018 reports sent.

* [**keytremor**](https://github.com/ds-kimi/keytremor) - Any app on an Apple Silicon MacBook can read the built-in accelerometer and gyroscope 800 times a second with no permission prompt, and every keypress shakes the chassis a little differently. A small neural network trained on those vibrations recovers 87.9% of characters on typing sessions it never saw, with no microphone, camera or keylogger; the repo ships a browser game, the full evaluation and defences.

## Development & Tools

* [**Goodbye Electron: Native Desktop and Web on Rune**](https://opencode.ai/changelog/v2.6.0) - OpenCode 2.6.0 drops Electron for Rust on Rune, with zero Chromium at launch, installers up to 40% smaller, automatic migration from 2.5.1 and the same app in the browser. The changelog also covers the automations workbench, a reworked sidebar and two levels of subagents by default.

* [**fast-anything**](https://github.com/EL4CTEO/fast-anything) - Instead of rewriting everything in Rust, rewrite the 5% that is slow: give it a slow command, and it profiles the run, tries changes in a private copy and shows the diff along with the time saved and the memory cost. It runs as a CLI, an MCP server or a plugin for coding agents.

* [**A background task's output file is rewritten in full every second while the command runs: 287 GB written in ~3.5 h for a 25 MB log**](https://github.com/google-antigravity/antigravity-cli/issues/1641) - A run_command step went to the background and never ended, the model turn finished a minute later and nothing cancelled or read the task. From then on the CLI truncated and rewrote the task's output file about once a second, 287 GB written in total for a log that had grown to 25 MB.

* [**NixOS & Flakes Book**](https://nixos-and-flakes.thiscute.world/) - An unofficial, opinionated book for beginners by Ryan Yin, taking NixOS and flakes from the first install through best practices, translated into several languages and licensed CC BY-SA 4.0.

* [**Ask HN: Are you using your co-workers vibecoded tools?**](https://news.ycombinator.com/item?id=50908326) - A Hacker News thread 344 comments deep about the internal tools everyone demos and nobody else uses: the poster has around 10 little tools on their team and each person only uses their own.

## Networking, Self-hosting & Web

* [**Immich alternatives tested: 5 apps, 1,144 photos, one Ryzen 9 5900X**](https://homebrewserver.club/immich-alternatives-tested.html) - Immich, Ente, PhotoPrism, LibrePhotos and Lychee on the same 1,144-photo library, measured for search, faces, RAM, disk and phone backup, plus six traps the quickstarts do not mention. Ente and Immich come out close at the top (6.64 and 6.56) and phone backup decides the order.

* [**Middleware Manager 5.0.0: mTLS that works alongside Pangolin, post-quantum TLS, and a sub-12 MB image**](https://www.reddit.com/r/PangolinReverseProxy/comments/1ymcuxu/middleware_manager_500_mtls_that_works_alongside/) - A release announcement in the Pangolin reverse proxy subreddit: mTLS that works alongside Pangolin, post-quantum TLS and an image under 12 MB.

* [**CleanYourTV**](https://cleanyour.tv/) - Switches off ads and bloatware on Android TV and Google TV over Wi-Fi, replaces the home screen with a small launcher and undoes everything with one command. No root, nothing uninstalled, 65,000 stars in the repo and a TV list to check your model against.

* [**The Enshittification Index**](https://enshittification.peng.ly/) - A dated, sourced and archived catalogue of price rises, new ads, paywalls, removed features and API lockdowns at big services since 2005: 479 entries across 158 services, with the worst recent ones and counters for how long since the last one.

* [**Cloud Lab · Volumetric skies**](https://cloud-lab-lovis.vercel.app/) - A WebGL 2 playground for procedural clouds: fly through the middle of a cumulus, drag the sun, sculpt the wind and step through the volume rendering passes, with a guided flight and 12-second clip recording.

* [**Internet Friends**](https://xkcd.com/3338/) - xkcd number 3338, with the mouseover text "Hello, internet friends."

## SDR, Radio & Hardware

* [**qFT8**](https://qft8.com/) - A free FT8 app for Android, iOS, Windows, macOS and Linux with no ads and no account, plug and play with 156 radios including the QMX and IC-7300. It also covers FT4, FT2, LQ8, JS8, WSPR, CW, RTTY, SSTV and SSB, with full auto, a live world map, POTA and SOTA spots and online logbooks.

* [**SignalAssassin: automatic signal detection and modulation recognition**](https://gergltd.com/signalassassin/) - An SDR receiver that keeps the last minute of the whole band in memory, so a box drawn around a signal on the waterfall can still be analysed after the signal went off the air. For each box it reports the modulation, symbol rate, bandwidth and level with the evidence, plus measured recognition curves in white noise; version 0.0.2, written in C++20 and Qt 6.

* [**NoModem: LTE on a $5 ESP32-S3**](https://github.com/jonathanmuller/NoModem) - No modem chip and no SIM card: the ESP32-S3's Wi-Fi radio becomes a software-defined radio, an LTE stack built with parts of srsRAN runs on the chip and a SoftSIM profile replaces the card, ending in a normal ESP-IDF network interface with real IP, UDP and TCP sockets. Includes a receive-only cell scanner.

## Emulation, Retro & Gaming

* [**Ptolemy**](https://github.com/dadanobel/ptolemy) - A PowerPC Mac emulator for Apple silicon that runs Mac OS 9.2.2 and Mac OS X 10.2 to 10.5 unmodified: PowerPC code is translated to ARM64 under Hypervisor.framework, and the guest's own drivers drive an emulated ATI Radeon 9700, Radeon 9000 or Voodoo 5 whose 3D work runs on the Mac GPU through Metal. Now at version 1.0, made by a human and several frontier models.

* [**FaceShip**](https://github.com/tangerineturtle1/FaceShip) - A static recompilation in Rust of the USA release of a Wii game: every PowerPC function in the executable is translated ahead of time and runs natively against a Rust reimplementation of the console, with a Vulkan renderer, any aspect ratio and any frame rate. Version 1.0.1, Windows first with experimental Linux and macOS ports.

* [**liongalahad/GTA-Radio**](https://github.com/liongalahad/GTA-Radio) - An Android app for the radio stations of Grand Theft Auto: pick a game, scan for stations and drop into one mid-broadcast, save favourites, and browse from the car display with Android Auto. Needs Android 8.0 or newer and no account.

## Cars & Driving

* [**Introducing openpilot 1.0**](https://blog.comma.ai/openpilot1.0/) - Ten years after the alpha, openpilot 1.0 gets steering, gas and brakes from a single end-to-end driving model trained on 10 million minutes of human driving, with no hand-written rules for red lights, lane lines or curves. Sleep detection is always on, and the page counts 335 supported cars and 420 million miles driven.

* [**Ferrari announces the resignation of Frédéric Vasseur**](https://www.ferrari.com/en-MY/formula1/articles/2026-vasseur-press-release) - Ferrari accepted the resignation of Frédéric Vasseur from his positions as Team Principal and General Manager of Scuderia Ferrari HP, with immediate effect.
