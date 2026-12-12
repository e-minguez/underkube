---
title: "What Edu is reading this week (Dec 5 - 12, 2026)"
date: 2026-12-12T07:00:00+01:00
draft: false
slug: 2026-12-12-what-edu-is-reading-this-week-dec-5-12-2026
aliases:
  - /posts/2026-12-12-what-edu-is-reading-this-week-dec-5-12-2026/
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
  - retro
  - sdr
---

Most of this week went into the plumbing under everything else: a Rust rewrite that makes Kubernetes schedule 16,000 pods a second, runtimes that get patched without rebuilding application images, and Linux as a set of replaceable eBPF components. The rest is a long list of emulation, desktop and radio projects, plus the court order that pushes Cloudflare's 1.1.1.1 out of Belgium.

## AI, Models & Tools

* [**EXCLUSIVE: DeepSeek weighs $250 billion IPO valuation, filing by early February**](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/) - Reuters reports, from two people with knowledge of the matter, that DeepSeek is seeking a valuation around $250 billion and aims to file the documents for a Shanghai listing by early February.

* [**OpenFace: the permanent archive for open-source AI**](https://openface.co/) - A mirror network for open models and datasets built on BitTorrent v2 swarms and HTTP WebSeeds, with zero central storage, zero-copy seeding from your Hugging Face cache and drop-in HF_ENDPOINT compatibility, so you can point a client at it or just pledge disk to seed an endangered archive.

* [**Joint statement from Anthropic and OpenAI on recent advances in cryptography**](https://www.anthropic.com/news/joint-statement-cryptography) - Researchers at both labs, while testing unreleased models, separately found weaknesses in some of the cryptography that protects the internet. The flaws are in the underlying mathematics and not an immediate threat to the public, but both labs back the US government's call to move faster to post-quantum standards.

* [**How much water and electricity does AI use?**](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) - OpenAI's own estimate of the energy, water and emissions behind a ChatGPT or Codex query, with the method, the data center breakdown and a section on what they still cannot measure.

* [**Nano Banana 3 brings precise creative control to your images**](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) - Google's new image model adds transparent backgrounds, characters that stay consistent across generations and multi-turn edits that hold up, the three things that made AI images tedious to work with.

* [**Hermes Agent 1.0.0 is here**](https://x.com/NousResearch/status/2130395444509323555) - Nous Research took Hermes out of beta: multi-machine group chats, prompt caching for around 15% lower API spend, permissioned desktop access for remote and cloud agents, local-to-cloud migration and new installer bundles.

* [**Mining crypto on bots in my digital tar pit: how I made $160 using AI scrapers**](https://gladeart.com/blog/mining-crypto-on-bots-in-my-digital-tar-pit-how-i-made-160-by-mining-crypto-using-ai-scrapers) - Jackie Glade runs pages built to trap AI crawlers, and noticed a new scraper that executes JavaScript. So the tar pit now serves a miner to the bots that make it through, with a write-up of the $160 it brought in.

* [**OpenWhip**](https://github.com/gitfrog1111/openwhip) - A tray app that drops a whip on the screen and sends Ctrl-C to Claude Code when it is going too slow, with five encouraging messages to pick from. It also lists a cease and desist letter from Anthropic as a completed roadmap item.

## Kubernetes & Infrastructure

* [**Solving the k8s-1m problem**](https://kyle.cascade.family/posts/solving-the-k8s-1m-problem/) - Karavel collapses etcd, the scheduler, the kubelet-facing API and the node lifecycle controller into one Rust process behind a stock kube-apiserver. On 100,000 fake nodes it took 20 seconds to get them Ready against 71 for stock Kubernetes, scheduled 16,000 pods/s against 156, and peaked at 2.8 cores instead of 25.5.

* [**Brewlet: update runtimes without rebuilding apps**](https://brewlet.sh/) / [**Introducing Brewlet**](https://techcommunity.microsoft.com/blog/appsonazureblog/introducing-brewlet-manage-golden-images-at-platform-speed/4576767) - Platform teams approve and rotate golden runtime images (a Python interpreter, a JVM) while application images stay unchanged, so a fix like the October PHP RCE lands without rebuilding and redeploying every app that uses PHP.

* [**OCI artifacts on node-managed runtimes**](https://dev.to/edera/oci-artifacts-on-node-managed-runtimes-3fee) - Edera explains where Brewlet sits next to Kata, gVisor and other isolation runtimes: those move the security boundary between pod and host, while Brewlet only changes how the software inside the sandbox gets delivered.

* [**Hydrophone: a lightweight Kubernetes conformance tests runner**](https://github.com/kubernetes-sigs/hydrophone) - Starts the official conformance image as a pod in a conformance namespace, waits for it and prints the results, so you can run the whole suite, a single test, or anything in between without dragging in a full test framework.

* [**docker-coredns: CoreDNS as a nip.io-like wildcard DNS**](https://github.com/deskoh/docker-coredns) - A small compose setup that answers 10.0.0.1.nip.io or app-116-203-255-68.nip.io with the embedded address, handy for local and lab environments where you need names that resolve without touching a real DNS zone.

* [**vLLM production stack**](https://docs.vllm.ai/projects/production-stack/en/latest/index.html) - The reference implementation for running vLLM as a cluster-wide inference stack on Kubernetes: scale from one instance to a distributed deployment without changing application code, then pick KV cache aware, load aware or prefix aware routing, plus Helm, CRD and KubeRay deployment paths and a monitoring dashboard.

## Linux, Desktops & Systems

* [**Suspend to RAM comes to Raspberry Pi 5**](https://www.raspberrypi.com/news/suspend-to-ram-comes-to-raspberry-pi-5/) - A preview of suspend to RAM for the Pi 5, CM5, Pi 500 and 500 Plus: everything shuts down except memory, so the board wakes in a second or two instead of booting, which is the state it was missing between on and standby.

* [**Surviving the RAMpocalypse: swap, zram and zswap on Linux**](https://blog.bosscher.ch/posts/linux_memory_hierarchy/) - Why running without swap is rarely optimal, and how swap, zram and zswap actually fit together in the page reclaim path, including what a compressed RAM block device buys you and when GPU memory is part of the hierarchy.

* [**maccurves: make your Linux touchpad feel like a MacBook's**](https://github.com/NayamAmarshe/maccurves) - Replaces libinput's acceleration curve with one measured on a real MacBook Air, adding smooth and momentum scrolling, finer cursor control and better palm rejection. Works on GNOME, KDE, Hyprland, Niri and Sway, no MacBook required.

* [**Olo Desktop**](https://olo-desktop.com/) - A Linux desktop in the spirit of BeOS: a Wayland window server plus 24 native apps written in Rust on one shared kit, yellow tabs and a Deskbar, and windows that AI agents can read directly. Installs beside GNOME on Fedora 44 and 45, MIT licensed.

* [**VAGUE Desktop Project**](https://vague-desktop.org/) - A fork of the Common Desktop Environment, explicitly no-AI, dragged into the modern Linux and UNIX landscape on X.org. The visual style is deliberately dated, and the authors are fine with that.

* [**eBPFOS: compile Linux into eBPF**](https://github.com/eunomia-bpf/ebpfos) - Every C function in Linux 7.1.8 gets compiled to an eBPF program, 66 to 70% of them pass the in-kernel verifier and around 91% can be replaced and restored in a running kernel, one cgroup or process tree at a time, with no hooks prepared in advance.

* [**Linus Torvalds fixes years of unreliable Wi-Fi on his XPS 13 with a one-line patch**](https://tech.yahoo.com/computing/articles/linus-torvalds-fixes-years-unreliable-124000222.html) - When the Ath10k firmware crashed, it reset an internal sequence number and every incoming packet looked like it came from the past, so traffic silently stopped while everything looked fine. Setting hw_restart_disconnect lets the driver reconnect on its own, and the fix is merged for Linux 7.4.

* [**iDroid: run unmodified iOS natively on Android**](https://github.com/tiann/iDroid) - Boots an unmodified iOS system up to the Home Screen inside an ordinary Android app, on the phone's own arm64 CPU, with no root, no flashing and no emulation: a small ikernel stands in for XNU, and the app pulls the firmware from Apple's servers.

## Networking, Home Lab & Security

* [**Cloudflare's forced withdrawal of 1.1.1.1 from Belgium**](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) - The Commercial Court of Brussels, at the request of DAZN and The 12th Player, ordered Cloudflare, Google and Cisco to block infringing sites through their public resolvers, with penalties of 100,000 euros per day. Rather than build DNS blocking into 1.1.1.1, Cloudflare stops answering requests geolocated to Belgium on January 2, 2027.

* [**Pangolin 1.28: DNS filtering, directory sync, and resources in the client**](https://pangolin.net/news/1-28-release) - Adds DNS filtering with free ad and malware blocking on every connected device, directory sync and permanent user IDs for Google Workspace and Entra ID, a resource browser in the clients, and CIDR aliases for overlapping networks.

* [**Vantage: a from-scratch LuCI theme and live dashboard for OpenWrt**](https://github.com/anothaDev/luci-theme-vantage) - Log into your router and see who is connected, how busy the connection is and what needs fixing: a rewritten LuCI theme plus a dashboard app, for OpenWrt 25.12 and 24.10.

* [**Topologifi: a live network map for OpenWrt**](https://github.com/d1-m4ss/topologifi) - Draws internet, router, ports and Wi-Fi bands down to every device with traffic moving along the lines, and flags the things worth a look: new devices, weak Wi-Fi below -70 dBm, and a gigabit device linked at 100 Mbit/s. ARM64 and x86_64 routers.

* [**What is your personal infosec setup?**](https://lobste.rs/s/l9iu1f/what_is_your_personal_infosec_setup) - A Lobsters thread, 85 comments deep, on what people actually do for their own security after a year of breaches: password managers, hardware keys, device separation, and one maintainer pointing out that compromised dev machines are the number one cause of supply chain attacks.

## SDR & Radio

* [**RF Analyzer user manual**](https://demantz.github.io/RFAnalyzer/) - The manual for an Android spectrum analyzer and demodulator that takes RTL-SDR, HackRF, Airspy, HydraSDR, rtl_tcp and KiwiSDR sources, with AM, FM, LSB, USB and CW demodulation, IQ recording and station lists synced from EiBi and the POTA and SOTA spots. Version 2.3 added a built-in RTL-SDR driver and true dBFS levels.

* [**OpenDial: hybrid digital radio for RTL-SDR**](https://github.com/ferrellsl/OpenDial) - An Android and Windows app for the hybrid digital FM and AM stations that carry Total Traffic Network or HERE data alongside audio: it draws the traffic maps and the weather radar the station transmits, with no internet connection needed. Formerly HiDef Radio Maps.

## Development & Web

* [**GitHub Sponsors took a $1,000 fee on a $1,000 donation**](https://hyperknot.com/blog/github-sponsors-fee-bug/) - OpenFreeMap's one-time sponsorships were never paid out: the receipts show the donation booked as GitHub's fee. GitHub confirmed and fixed it the day after the post, paying the full $5,482 and auditing past payments.

* [**Programming vehicles in games**](https://wassimulator.com/blog/programming-vehicles-in-games) - A long talk write-up on what it takes to make a car feel right: engine torque curves, a gearbox, the tire model with slip ratio and slip angle, the friction circle, and how all of it integrates onto the chassis.

* [**EVA-UI: React components for alarms, telemetry and control rooms**](https://www.ff.bio/ui/evangelion) - 42 accessible React components in the visual language of Neon Genesis Evangelion: connectors, hex fields, countdowns, logic flows, waveforms and alarm states, in Original, Modern and Mono themes.

* [**materia-ui: Final Fantasy VII UI library for React**](https://www.materia-ui.com/) - 45 pixel-accurate Final Fantasy VII React components, six classic window colour themes and the game's menu sound effects bundled as Web Audio.

## Hardware, 3D Printing & Making

* [**FreeCAD 26.3 is out**](https://www.freecad.org/news/freecad-26-3-is-out/) - The first release on the new calendar versioning, three releases a year. Highlights: switching documents without completing pending tasks, atomic background recomputes, and a new Mass Properties panel for volume, mass, surface area, centre of gravity and inertia.

* [**Ender-3 V3 SE: Marlin 2.1.x setup guide**](https://navaismo.github.io/Marlin_bugfix_2.1_E3V3SE/) - A step-by-step guide to building and flashing Marlin for the Creality Ender-3 V3 SE, with separate paths for printing from SD, through OctoPrint, or host-only, written for people who do not want to dig through configuration files.

* [**Manual transmission pen**](https://www.roulton.com/products/manual-transmission-pen-stainlesssteel) - Roulton sells the first pen built around a manual transmission, in stainless steel, as something to fidget with: the pitch is stress relief, less anxiety and better focus. The page was rate limiting me, so this one comes from the saved bookmark.

## Gaming, Retro & Emulation

* [**xpdefrag: the Windows XP defragmenter in your browser**](https://xpdefrag.pages.dev/) - A faithful reconstruction of the XP Disk Defragmenter, running on made-up drives that each get their own history of installs and deletions, so the red blocks come from something. Nothing touches your real disk.

* [**Earth 64: any place on Earth as a Super Mario 64 level**](https://supermochi64.github.io/earth64/) - Draw a rectangle on a satellite map and it builds that area, buildings, streets, trees and terrain, into a Super Mario 64 level. You supply your own ROM, it runs in your browser, and the result plays in any N64 emulator.

* [**PPSSPP 2.0: XMB, LLE and so much more**](https://www.ppsspp.org/news/release-2.0/) - The PSP emulator finally rolls the version number over for its XMB interface, low-level emulation work and a long list of fixes, after years of 1.x releases.

* [**3DNewLand: Super Mario 3D Land recompiled for PC**](https://github.com/gminustwo/3DNewLand) - Takes your own decrypted 3DS dump and recompiles the game's code into a native program, no emulator involved: one screen at up to 144 FPS, widescreen, and the touch screen's menus drawn over the game with their buttons on your controller.

* [**BM-DOS: DOSBox on bare metal Raspberry Pi**](https://github.com/mmoroca/baremetaldos) - No Linux, no desktop, no window manager: the Pi boots straight into a DOS prompt, and the same tree builds for the Pi 3, Pi 4 family and Pi 5. It brings up Ethernet or Wi-Fi in the background and implements IPX over UDP, so a pile of Pis can join a DOOM LAN match.

* [**SF2000/GB300 first steps and Multicore setup**](https://retromods.pl/blog/gb300-setup/) - The simplest route to installing Multicore on the Datafrog SF2000 and GB300 handhelds: prerequisites, adding ROMs, reloading the game list, Game Boy palettes, RTC settings for GBA and GB, and updating a GB300 to v2.

* [**GTA VI Radio**](https://radio.gtaviservice.com/) / [**Source**](https://github.com/MTheUnexpected-1/GTA6-Radio) - An unofficial browser radio station set in Leonida, with a now-playing display, animated spectrum bars and a dashboard showing a Miami clock and simulated weather while it plays.

* [**Queen's Domain Atlas**](https://queensdomainatlas.com/?view=3d&area=) - A map and wiki for Queen's Domain: all 15 areas in textured 3D or 2D floor maps, Crystal Monuments, Wing Altars, bosses, hidden weapon stats, 188 bestiary entries, and a save import that shows what you are still missing.
