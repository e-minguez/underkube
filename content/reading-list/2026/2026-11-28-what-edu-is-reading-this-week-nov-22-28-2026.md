---
title: "What Edu is reading this week (Nov 22 - 28, 2026)"
date: 2026-11-28T07:00:00+01:00
draft: false
slug: 2026-11-28-what-edu-is-reading-this-week-nov-22-28-2026
aliases:
  - /posts/2026-11-28-what-edu-is-reading-this-week-nov-22-28-2026/
categories:
  - Reading
tags:
  - newsletter
  - links
  - tech
  - security
  - linux
  - ai
  - kubernetes
  - networking
  - hardware
  - sdr
  - retro
  - gaming
  - macos
---

Nvidia's board put Jensen Huang back as CEO days after he resigned, and the stock had its best day since 2003. Under that, a pre-authentication root bug that sat in Linux nfsd for twelve years, two million planted canaries showing how prompts leak through AI routers, and a long stretch of MSM8916 modems, R36S clones and classic Mac emulation.

## Security

* [**NFS2ROOT: a 12-year-old pre-auth remote root in the Linux kernel NFS server**](https://opensec.in/blog/nfs2root-cve-2026-99362) - CVE-2026-99362, CVSS 9.8: an NFSv4.1 client shrinks its reply cache to zero bytes and makes nfsd4_sequence copy a full reply into an empty heap buffer, an 80-byte copy where 61 bytes land past the end of the object and 40 of them are chosen by the client. Every kernel since 3.16 carries it, ANSSI sent the fix upstream, OpenSec turned it into a root shell over tcp/2049, and it is fixed in 6.12.117, 6.18.61, 7.3.2 and 7.4-rc1.

* [**The next circle of security hell**](https://blogs.gentoo.org/mgorny/2026/10/27/the-next-circle-of-security-hell/) - Michał Górny follows up his earlier post on the modern packager security nightmare: everyone and their chatbot now files vulnerability reports, most bug bounties were discontinued because of slop but the reports keep coming, and maintainers have to judge REDoS-class performance bugs without knowing how the software is used. The sting is that security fixes keep arriving bundled with features and API changes, and the thread notes that the CRA left that door open.

* [**Researcher plants 2m canaries into the AI supply chain**](https://arstechnica.com/security/2026/11/a-leaky-ai-supply-chain-is-exposing-secret-user-data-at-an-alarming-rate/) - HD Moore sent nearly two million prompts, each carrying a unique AWS key, SSH password or private repository URL, through AI routers such as OpenRouter and Vercel. Three hosting providers had been breached and every request in those windows was stolen, some of them marked zero data retention, and the bait keys were used tens of thousands of times in AWS API calls. Some resellers logged prompts themselves to pull in cheap traffic.

## AI, Models and Hardware

* [**llm-d-inference-sim**](https://github.com/llm-d/llm-d-inference-sim) - A vLLM simulator for everything around the model: an OpenAI-compliant server that reproduces token streaming, latency and vLLM Prometheus metrics without a GPU, so routing, scheduling, KV cache locality, LoRA adapter lifecycles and disaggregated prefill can be tested deterministically.

* [**LLMKube**](https://llmkube.com/) - A Kubernetes operator for self-hosted inference, Apache-2.0 and at v0.10.19: write a Model and an InferenceService, get an OpenAI-compatible endpoint, with vLLM, SGLang, llama.cpp, TGI and MLX runtimes and the same spec on NVIDIA, AMD, Intel or Apple Silicon.

* [**Vibecoding an inference chip**](https://ankitg.me/blog/vibecoding-inference-chip/) - Ankit Gupta pointed coding agents at an FPGA and got LLM inference running on it, about three million lines of code, on a large token budget and with a series of surprises on the way.

* [**ChatGPT shrunk down to run on a Super Nintendo**](https://www.theregister.com/offbeat/2026/11/21/chatgpt-shrunk-down-to-run-on-a-super-nintendo/5311418) - Benj Edwards distilled a 2.2-million-parameter offshoot of GPT-OSS-120b into a SNES ROM: 4 MB for the model, 19 MB with a fact book built from the opening sentences of 150,000 simple Wikipedia articles. It knows about 8,000 words and is confidently wrong often, and the pure build runs from a custom cart without the Super FX chip, though answers get worse without it.

## Cloud, Kubernetes and DevOps

* [**Your phone is a Kubernetes node**](https://www.reddit.com/r/kubernetes/s/TXVuywNw9h) - The r/kubernetes post by Setheron (179 votes, 26 comments) about running a phone as a node in a cluster.

* [**Testing Terraform with AWS Emulator**](https://notes.hatedabamboo.me/terraform-tests-with-aws-emulator/) - Plan is green and apply dies on an obscure error saying a resource cannot be changed. AWS Emulator serves real AWS API endpoints locally so the apply path can be exercised without an account, and the post walks through what that catches and what it still cannot.

* [**TIL: GitHub Actions accepts invalid YAML**](https://yossarian.net/til/post/github-actions-accepts-invalid-yaml/) - A flow-style node nested in a block collection has to be indented one space deeper than its parent, and Actions accepts several of these invalid productions anyway, which is why a conforming parser cannot read some real workflows. The bug report behind it had been open for a year and a half.

* [**Upptime**](https://upptime.js.org/) - An uptime monitor and status page that runs entirely on GitHub Actions: checks every five minutes, response times versioned in the repository, a Svelte status site with outage history, and notifications to Slack, Telegram or a webhook.

## Linux and Systems

* [**xnulinux**](https://github.com/AFK-surf/xnulinux) - XNU built from Apple's published sources and loaded as xnu.ko inside an unmodified arm64 Linux kernel, with a small fki.ko lending it memory, timers, files, network and GPU. On a stock Ubuntu kernel, insmod boots a macOS 27 disk made by Apple's own installer to the desktop, next to Linux processes on the same CPUs with no hypervisor, and it runs on a DGX Spark with four CPUs and 8 GiB.

* [**Gliver completes the Guix desktop**](https://dustycloud.org/blog/gliver-completes-the-guix-desktop/) - Christine Lemmer-Webber on the Guile window manager in the StumpWM and Emacs style that she wants to use every day: live-hackable, participatory, with a REPL socket at ~/.local/state/gliver/repl.sock and Geiser able to jump straight to a definition. Version 0.0.5 is what the Guix packaging patch waits on.

* [**SECentral**](https://secentral.github.io/) - Self-hosted SELinux observability with an error-tracker mindset: lightweight Go agents ship audit evidence and host state, related AVC denials become issues with the original records kept, and configuration drift is compared against policy catalogue references. It does not deploy policy changes, and it is explicit that audit2allow output is not proof.

* [**f2img**](https://github.com/Ymsniper/f2img) - Packs files and folders into encrypted PNGs through tar, zstd and gpg -c, one image per chunk at 1824 px and roughly 10 MB, then decodes them back byte for byte. Written for photo services that store uploads untouched, and a round trip through Amazon Photos came back identical.

* [**Omamobile**](https://omamobile.org/) - Native Omarchy on phones: Arch Linux ARM, Hyprland and Omarchy's own apps on a mainline kernel with no Android underneath, plus a touch shell with lock screen, notifications, widgets, camera and voice typing that stays on the device. The Pixel 7 Pro is at 22 of 22 parts working, the 9a at 18 of 22.

* [**Omarchy Hyperdyne theme**](https://github.com/Xkalin1990/omarchy-hyperdyne-theme) / [**Omarchy Arasaka Corp theme**](https://github.com/Xkalin1990/omarchy-arasaka-corp-theme) - Two full desktop bundles from the same author: an Alien: Romulus Hyperdyne terminal in amber and crimson with Qt Quick phosphor glow, scanlines and a Hyprland CRT shader that turns itself off when a browser or IDE is in front, and a Cyberpunk 2077 Arasaka fork with a crimson palette, Plymouth bootsplash, screensaver and Ghostty shader.

* [**usb-rea generates a Linux driver for your Windows-only USB gadget**](https://www.cnx-software.com/2026/11/27/usb-rea-generates-a-linux-driver-for-your-windows-only-usb-gadget/) - Captures USB traffic from a gadget that only ships with a Windows program, using USBPcap or usbmon while you click through the vendor app, then infers the command structure (constants, counters, CRCs, lookup tables) and writes a protocol report plus a pyusb driver for Linux. Tested against an NZXT Kraken and a SteelSeries Rival 100, where it recovered the liquidctl fan command byte for byte, and it can also run as an MCP server.

## Linux on Macs

* [**VorT2x**](https://vort2x.org/) - One command on macOS builds the USB stick, then the installer brings T2 support to stock Fedora 45: Touch ID, Touch Bar, speakers, Wi-Fi and fans, with macOS kept alongside. Version 0.3.2 adds a dashboard that checks every T2 part on your Mac and reports what works.

* [**FX Steam Launcher**](https://fxgl.github.io/steamac/) - Valve's official ARM64 SteamOS, the Steam Frame build, in a lightweight VM on Apple Silicon: GPU-accelerated Windows games through DirectX to Vulkan to Metal, any controller, native sound, signed and notarized by Apple.

## Development, Web and Design

* [**Assume People Are Not Interested in Your Blog Post**](https://danielsada.tech/blog/assume-people-are-not-interested-in-your-blog-post/) - Tell the reader up front who the post is for, the way engineers at Snowflake opened every email with "if you do not work in this part of the code, you can stop reading". One minute, and the whole argument is there.

* [**UI style guides**](https://aresluna.org/ui-style-guides/) - A library of UI style guide and guideline documents, with covers from the Amiga, the Apple Lisa and the Apple IIe through early and later iPhones, iPad models and three eras of Android.

* [**Intel One Mono**](https://github.com/intel/intel-one-mono) - A monospaced family designed by Frere-Jones Type with Intel for low-vision developers, with a panel of low-vision and legally blind developers reviewing every stage: four weights with italics, over 200 Latin-script languages, and programming ligatures behind ss01 to ss03.

* [**Button Sounds**](https://buttons.joshwcomeau.com/) - More than 50 professionally recorded, multi-sampled clicks and toggles for interfaces, free and distributed through npm.

## Modems, Radios and Handhelds

* [**OpenStick**](https://openstick.org/) - The community hub and one-click installer that puts Debian on MSM8916 4G USB modems (UZ801, UFI003, UFI001B and C, HMUF02-V05, SP970), backing up the factory eMMC partitions and keeping the IMEI and QCN calibrations.

* [**dongie-rs**](https://github.com/derpyspike/dongie-rs) / [**dongie-ims**](https://github.com/derpyspike/dongie-ims) - A dashboard and an IMS service for a Debian MSM8916 stick: dongie-ims keeps the SIM registered over VoWiFi, or VoLTE with fallbacks, through an IKEv2 and SWu tunnel to the ePDG without touching routes or modem profiles. dongie-rs is a 2 MB Rust binary that shows signal and data use, sends SMS, manages Wi-Fi, WireGuard and Tailscale, and takes calls in the browser over WebRTC with G.722 HD audio.

* [**ims-go**](https://github.com/damonto/ims-go) - A Go library for IMS registration over Wi-Fi Calling or LTE, with SMS, USSD and voice APIs, pure-Go AMR-WB and AMR codecs, and adapters for QCOM and MBIM VoLTE on Linux. It is what dongie-ims registers with.

* [**msm8916-openwrt**](https://github.com/akbar-npj/msm8916-openwrt) - OpenWrt 25.12.6 on a 6.12 kernel for the same family of 4G sticks, with WPA3 on the WCN36xx radio, Bluetooth, a persistent ext4 overlay on eMMC, and in-device firmware upgrades that verify the image for their own board and refuse a jump the device cannot apply.

* [**Game SIGINT**](https://github.com/YD1RUH/Game_SIGINT) - An 8-bit flavoured signals intelligence game in a single Windows exe: pick an SDR, antenna, cable and LNA, sweep and demodulate, break Caesar, Vigenere, XOR and rail fence ciphers, take bearings, track GEO and LEO satellites with TLEs and Doppler, then report to command. Optional rotctld and rigctld, 11 training modules, English, Indonesian and Japanese.

* [**I ported Linux 7.2 to the R36S clone that ArkOS cannot run on**](https://www.reddit.com/r/SBCGaming/comments/1y219rl/i_ported_linux_72_to_the_r36s_clone_that_arkos/) / [**nzeus-deck**](https://github.com/nzeuslab/nzeus-deck) / [**armbian-r36s**](https://github.com/ohjhas/armbian-r36s) - The R36S V2.7 clone with the HiChip E3100 chip, the one ArkOS and the other firmwares cannot boot, now runs Linux 7.2 and Debian 12 from the SD card: install.bat on Windows, a small desktop with terminal, Python, Wi-Fi, Bluetooth, OBD-II car tools and an oscilloscope, and uninstall.bat to put the original system back without touching the flash chip. Armbian Trixie for the R36S is the other route.

* [**Hollow Knight**](https://portmaster.games/port/?name=hollowknight) - The PortMaster port runs the game on Unity's own Android player rather than an emulator: bring your own GOG or Steam Linux copy, and the first launch builds it on the handheld, one to three hours once. It needs a 64-bit ARM system with GLES 3, and saves and settings stay in the port folder.

* [**deep-tempest**](https://github.com/emidan19/deep-tempest) - Deep learning on top of gr-tempest to clean up TEMPEST captures, the Van Eck style eavesdropping on a display through its unintended HDMI emissions: the repository holds the model, the training code and the comparison against the unmodified gr-tempest output.

## Retro Computing and Emulation

* [**ClassicMac**](https://github.com/amcchord/ClassicMac) / [**RetroBoot**](https://github.com/amcchord/RetroBoot) - Two sister projects on the same custom QEMU stack. ClassicMac 5.0.1 is a desktop app that emulates a 68040 Quadra 800, a Power Mac G4 running Mac OS 8, 9 and Tiger, and a Pippin, with experimental Copland, on Apple Silicon, Windows 11 and Linux. RetroBoot 3.5.0 turns a spare PC, Intel Mac, Raspberry Pi or Gemini PDA into a machine that boots straight into Mac OS with the startup chime.

* [**SimpleNetInstallPPC**](https://github.com/Caipe97/SimpleNetInstallPPC) / [**r/VintageApple**](https://www.reddit.com/r/VintageApple/comments/1y6duwj/simplenetinstallppc_install_os_x_without_usb_or/) - A NetBoot server for installing Mac OS X 10.0 to 10.5 on PowerPC Macs over Ethernet, written in Python with only the standard library, built into a single file, with a web UI on localhost. It removes the two usual obstacles: making a bootable USB stick and living with USB 1.1 speeds.

* [**Golden Sun Recompiled**](https://shmargus.github.io/GSRecomp/) - Both Golden Sun games recompiled into native programs for Windows, Linux and Android instead of emulated, with a wider view, a randomizer, challenge mode, a seamless mode that carries one game into the next and six languages. Test release 0.9, free, and you bring your own game files.

* [**tinyhat**](https://github.com/xyproto/tinyhat) - A Linux distro on archlinux32, Arch Linux and Arch ARM that fits on a 1 GB stick and uses under 100 MB of RAM: SDL3 and Wayland, ScummVM, DosBox-X and ZSNES, LibreSprite, ft2-clone, C and assembly toolchains, cc65 for SNES, and bit-identical reproducible builds with signed checksums.

## Industry

* [**NVIDIA Board Reinstates Jensen Huang as President, CEO and Board Director**](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director) / [**Nvidia stock has best day since May 2003**](https://finance.yahoo.com/technology/article/nvidia-reinstates-jensen-huang-as-ceo-stock-rockets-141145439.html) - Huang resigned as president, CEO and director and the board put him back days later, with Colette Kress returning to CFO after serving as interim CEO, while an independent committee continues its investigation into a foreign intelligence effort aimed at him. The stock rose about 30% and added close to a trillion dollars of market cap, its best day since May 2003.

## Gaming, Fun and Misc

* [**I Tracked Down All 60 Birds in GTA 6**](https://www.audubon.org/magazine/birds-of-gta-6-field-guide-vice-city-wildlife) - Audubon sent a birder through Leonida: Roseate Spoonbills in the Grassrivers, gulls over Vice Beach, how the spotting mechanics work and what the artists at Rockstar got right, in a game that made 1.8 billion dollars on its first day.

* [**GTA 6 PC port race live**](https://rumble.com/v7ivgxm-gta-6-pc-port-race-live-swaggely-vs-hyphennn-vs-victory-vs-xcl.html) - A live stream of developers racing to recompile GTA 6 for Windows, with Darkworldhm, Swaggely, hyphennn, Victory and XCL among the names in it.

* [**Pokemon Childhood Version**](https://wheybags.com/blog/pokemon_childhood_version.html) - A romhack of the first generation games that implements the urban legends: Mew under the truck, spamming A to raise the catch rate, a 1 in 256 chance for Magikarp splash to one-shot, Bill's garden after talking to him 100 times, Pikablu, and Professor Oak once the Pokedex is complete. It ships as a browser patcher for your own ROM, not a hosted file.

* [**At the Helm**](https://prizmgame.itch.io/at-the-helm) - A cozy sailing game for the Playdate, where the crank is the helm and the D-pad chooses what it does: an endless procedural sea, island ports, delivery jobs and route planning in the full game. The demo has no trading or progression yet, nine dollars, Windows, macOS, Linux and Playdate.

* [**SPELUNKR**](https://spelunkr.tv/?home) - Cable TV, but weirder: 24/7 synchronized channels of forgotten Internet Archive video.

* [**SimCity - SNES OST**](https://www.youtube.com/watch?v=5Ns3pieZS_k) - The Super Nintendo soundtrack, with the tracklist in the description.

* [**Kiteboarding save**](https://www.reddit.com/r/nextfuckinglevel/comments/1y4vs4z/kiteboarding_save/) - A short clip from r/nextfuckinglevel, credited to @yucel_paralik.

* [**Immersive Interactive Warm-Up**](https://www.youtube.com/watch?v=GT_p2P7NQDg) - A full-body follow-along warm-up routine for kids and adults.

* [**nospeaker**](https://github.com/os6/nospeaker) - Drives the haptic motor in a Force Touch trackpad up to 4,000 times a second, fast enough to be heard, and turns it into a voice. One command and about a minute and a half, no speaker involved, signed and notarized by Apple.

## Learning and Making

* [**The Maker Mind Map**](https://makermindmap.io/) - An interactive map of practical making, from setting up a shop and choosing materials to tools, design, repair, documentation and maker culture, in about 30 languages.

