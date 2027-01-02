---
title: "What Edu is reading this week (December 26 - January 2, 2027)"
date: 2027-01-02T07:00:00+01:00
draft: false
slug: 2027-01-02-what-edu-is-reading-this-week-dec-26-jan-2-2027
aliases:
  - /posts/2027-01-02-what-edu-is-reading-this-week-dec-26-jan-2-2027/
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
  - retro
  - gaming
  - android
---

A ZeroTier security incident and an Ansible Galaxy outage share the week with battery work for Apple Silicon, a PlayStation Portal running Android 15 and a new place to follow kernel news. Along the way there is also a Game Gear port of Pokemon Red and a Game Boy cartridge that tunes FM radio.

## AI, Models & Agents

* [**Inside the Mind of a DeepSeek Engineer**](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) - Fred Gao introduces a year-end essay by Liu Shengyu, a DeepSeek researcher specializing in kernel work who delivered the attention kernel for V4.1, on the China-US AI race, open versus closed models and the idea he calls the Big Sleep Theory.
* [**OpenUncensored**](https://openuncensored.com/) - A gateway in the style of OpenRouter for 85 abliterated and uncensored models behind one OpenAI-compatible API, routed by what a model refuses, what it breaks and how fast it runs, with a leaderboard, per-token prices, and desktop clients for Mac, Windows and Linux.
* [**Time to DeClaude**](https://de-claude.net/) - A community tracker for people leaving Claude: policy changes, account bans, research limits and appeals collected with dates and sources, plus guides for exporting data and cancelling, and a list of alternatives and developer checks.
* [**A deep dive into T3 Code**](https://flaviocopes.com/t3-code/) / [**pingdotgg/t3os**](https://github.com/pingdotgg/t3os) - Flavio Copes writes a practical guide to T3 Code v0.1.18 covering worktrees, checkpoints, running several agents, MCP tools, previews and remote access. t3os is a headless system from the same team, built to run agents on a spare PC: early alpha, a pile of hacks on top of Ubuntu 26.04 and it erases the disk.
* [**Performance Prompts**](https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html) - Brendan Gregg on the third era of performance engineering, now built on prompts, skills and agents, with the optimization prompt he uses in production (wait for an enumerated, sorted table of wins before writing code) and his talks from SREcon EU and Linux Plumbers.

## Linux, Kernel & Systems

* [**Progress Report: Linux 7.4**](https://asahilinux.org/2026/12/progress-report-7-4/) - The Asahi Linux report for the Linux 7.4 cycle: initial M5 DeviceTrees that boot to a framebuffer, CPU operating point information for M3 SoCs for energy-aware scheduling and frequency control, and audio playback up to 96 kHz on the speakers and 192 kHz on the headset jack.
* [**M4 Max on Linux: up to 2.8× the battery life**](https://axxzywastaken.github.io/aurora-feed/) / [**Hacker News discussion**](https://news.ycombinator.com/item?id=51080048) - One 16-inch M4 Max MacBook Pro measured before and after 18 battery fixes: idle power goes from 3.49 W to 2.38 W, video in a player from 8.83 W to 3.16 W (2.8x battery life). The test used a very dim screen and short samples, which the 768-point thread questions.
* [**Linux man-pages project maintenance**](https://lwn.net/ml/all/ay2sbs7hA4yy04_x%40devuan/) / [**Maintainer halts work as sponsors fall from five to three**](https://mlq.ai/news/linux-man-pages-maintainer-halts-work-after-sponsors-fall-from-five-to-three/) - Alejandro Colomar tells the linux-man, shadow, glibc and kernel mailing lists that he is stopping work on the man-pages and shadow projects temporarily and indefinitely: the sponsorship started at the low end of what he proposed, never grew, and sponsors fell from five to three. Google patch rewards for shadow stopped too.
* [**kernel.news**](https://knews.dev/) - Linux kernel news collected on one page: release announcements, LWN and Phoronix coverage, vendor blogs, CVE notices and forum threads, sorted by plain keyword rules with no hand rating and no language model, filterable by topic and source, with an Atom feed.

## Infrastructure & Outages

* [**Galaxy.ansible.com is in limited functionality mode**](https://forum.ansible.com/t/galaxy-ansible-com-is-in-limited-functionality-mode/47041) / [**Ansible Galaxy down over 24 hours, no ETA (Hacker News)**](https://news.ycombinator.com/item?id=51079983) - After Galaxy went unavailable, the Ansible team says a full check of every collection and role against on-disk copies and checksums found no corruption or tampering. Downloads are back, uploads stay off, web sessions and Galaxy tokens were invalidated, and the 249-point thread is blunt about the communication.
* [**ZeroTier System Status**](https://status.zerotier.com/posts/details/PEAUZTB?ref=selfh.st) - The incident post for the December 21 security incident: unauthorized access between December 18 and 22 reached the internal network, databases, limited billing data and possibly code repositories, traced to a previously unknown zero day in the Legacy Central codebase, now patched. Hosted controller keys may have been exposed, self-hosted controllers and the ZeroTier One software are unaffected, and the post includes steps to recreate a network.

## SDR, Hardware & Electronics

* [**kaboom748/ESPBoOm8266**](https://github.com/kaboom748/ESPBoOm8266) - Raw I/Q capture and a WebSDR that uses its own 2.4 GHz radio: a 90 MHz panorama across 2,392 to 2,482 MHz taken as three overlapping 40 MHz snapshots, viewed from one HTML file in desktop Chrome over USB or Wi-Fi. Reception was experimentally verified at 1877.5, 1955, 2147.5 and 2650 MHz.
* [**FM Radio Cartridge for Game Boy**](https://epbarger.github.io/electronics/2026/08/25/game-boy-fm-radio-cartridge.html) / [**Orange FM**](https://orangegb.com/orangefm/) - Evan Barger writes about building Orange FM, a Game Boy cartridge that tunes 64 to 108 MHz FM with a Silicon Labs SI4705, plays audio through the console speaker via the cartridge bus or through an on-cart stereo headphone amp, stores 12 presets and shows RDS text. Boards are sold by insideGadgets and there is a DIY kit.

## Development & Web

* [**JSON Huang: an algorithm for parsing JSON on GPUs**](https://chunkofcoal.com/posts/gpu-json/) - Part 1 of a series on parsing JSON on a general-purpose GPU: why a comma needs to know what came before it, how maps, monoids and prefix scans express that in parallel, and a parser the author is tuning to beat simdjson on throughput and energy.
* [**Semantic Versioning is Dead**](https://mike.daless.io/posts/2026/12/semantic-versioning-is-dead.html?ref=selfh.st) - Mike Dalessio argues that SemVer made sense when upgrades were expensive and deferring them was cheap, and that in the age of AI, with everyone expected to upgrade all the time, backwards compatibility matters less than investing in upgrade capability.

## Gaming & Handhelds

* [**Q-HEN: Android 15 for PlayStation Portal**](https://x.com/theflow0/status/2138034138032795698?s=09) - Andy Nguyen publishes Q-HEN, which unlocks the original PlayStation Portal and installs an Android 15 GSI on its Snapdragon SG4150P, with Bluetooth, DualSense haptics and adaptive triggers, and PlayStation Link audio, on firmware 7.3.0 or earlier.
* [**hydraxis0/qRemoteLan**](https://github.com/hydraxis0/qRemoteLan) - A native LAN Remote Play bridge between a rooted PlayStation Portal and a homebrew PS5: no PSN, no third-party client and no PC needed while playing, so adaptive triggers, haptics and the stock Portal UI keep working. Needs a rooted Portal on 5.1.0, 6.0.0 or 7.3.0 and a payload-loaded PS5 on 8.00 to 13.60.
* [**NetHack 5.0.1: Release Notes**](https://www.nethack.org/v501/release.html) - NetHack 5.0.1 was released on December 23 with over 200 bug and security fixes on top of 5.0.0; saved games and bones files from 5.0.0 still work on the same platform.
* [**hudsonbrendon/pokered-gg**](https://github.com/hudsonbrendon/pokered-gg) - Pokemon Red and Blue translated to the Sega Game Gear from the pret/pokered disassembly: not an emulator, with video, sound, save and input code replaced for the Game Gear and every scene compared against the original up to the credits, though nobody has played it from start to finish yet. The repository ships no game data.

## Retro, Culture & Misc

* [**Windows 3.1 source code leaked**](https://www.osnews.com/story/147188/windows-3-1-source-code-leaked/) - Someone uploaded to archive.org the source code of the Windows 3.1 version that shipped inside IBM OS/2 2.x, described there as a raw dump of a CD, and OSnews explains why OS/2 carried copies of Windows 3.x and MS-DOS in the first place.
* [**keir.is/revving**](https://keir.is/revving/m) - A procedural engine sound toy: 52 engines, no samples, every sound generated as cylinders firing into a pipe, driven by holding the throttle and tapping the paddles.
* [**eSIM.GG: one number, 144 countries**](https://esim.gg/) - A prepaid Estonian +372 number on an eSIM for 2.99 euros one-time that works in 144 countries, with pay-as-you-go data, a balance that does not expire as long as the line is used once a year, and optional routing of traffic through a server of your own.
* [**STOP OMARCHY: Boycott Tech Far-Right Backers**](https://stopomarchy.org/) - A protest site campaigning against the Omarchy and Omacom Foundation, arguing the distribution is a political project funded by tech executives and companies, and listing the patrons and the pledges that add up to nearly 24 million dollars.
