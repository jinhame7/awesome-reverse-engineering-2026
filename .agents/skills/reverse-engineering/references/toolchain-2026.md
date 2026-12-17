# Reverse Engineering Resources — Modernized 2026 Edition

Built 2026-12-16 for Hame, merging and updating two 2019 lists:

- [wtsxDev/reverse-engineering](https://github.com/wtsxDev/reverse-engineering) — 149 curated links, last commit 2019-03-07.
- [alphaSeclab/awesome-reverse-engineering](https://github.com/alphaSeclab/awesome-reverse-engineering) — claims 3,500+ tools and 2,300+ posts, last commit 2019-12-31.

Rules used: keep what is still the canon, replace dead projects with their
maintained successors, drop bulk "recent add" entries, add the framework
tooling both lists lacked (Flutter, Hermes, IL2CPP, Unreal), and mark
maintenance status where it matters. Every link below was checked against
current search results on 2026-12-16; anything not verified is listed at the
end instead of guessed. Live-malware download collections from the originals
are deliberately not linked.

## Core static analysis

- [Ghidra](https://ghidra-sre.org/) — NSA free/open-source disassembler, decompiler, scripting and team RE framework.
- [IDA Pro](https://hex-rays.com/) — Hex-Rays commercial disassembler/decompiler/debugger, industry standard (paid, free tier exists).
- [Binary Ninja](https://binary.ninja/) — commercial RE platform with layered ILs, decompiler, debugger and strong API (paid, free tier exists).
- [radare2](https://github.com/radareorg/radare2) — scriptable command-line RE framework for triage, patching and automation.
- [Rizin](https://github.com/rizinorg/rizin) — radare2 fork focused on usability and a stable API.
- [Cutter](https://github.com/rizinorg/cutter) — Rizin GUI with Ghidra decompiler integration.
- [Hopper](https://www.hopperapp.com/) — affordable commercial disassembler/decompiler/debugger for macOS and Linux, strong Mach-O/ObjC/Swift support.
- [Capstone](https://github.com/capstone-engine/capstone) — multi-architecture disassembly library for building analysis tools.
- [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) — popular community MCP bridge letting AI agents drive Ghidra (community project, not NSA-official).

## Triage, binary formats, hex editing

- [Detect It Easy](https://github.com/horsicq/Detect-It-Easy) — identifies compiler, linker, packer and protector for PE, ELF and Mach-O. Replaces PEiD.
- [APKiD](https://github.com/rednaga/APKiD) — identifies APK compilers, packers, protectors, and obfuscators.
- [PEStudio](https://www.winitor.com/) — static Windows executable triage: imports, strings and suspicious indicators (free basic, paid pro).
- [LIEF](https://github.com/lief-project/LIEF) — parse and modify ELF, PE, Mach-O, DEX and OAT from Python, C++ or Rust.
- [pefile](https://github.com/erocarrera/pefile) — Python library for parsing/editing PE headers, sections, imports and resources.
- [MachOView](https://github.com/gdbinit/MachOView) — visual Mach-O browser/editor (repo self-described as frozen in time; last push 2024-07-22, not archived).
- [CFF Explorer](http://www.ntcore.com/exsuite.php) — PE editor/viewer with resource editor and import tools (legacy; long unmaintained, use with care on malformed files).
- [ImHex](https://github.com/WerWolv/ImHex) — free cross-platform hex editor for reverse engineers with pattern language and format decoding.
- [010 Editor](https://www.sweetscape.com/010editor/) — commercial hex editor with Binary Templates for parsing structured formats.
- [HxD](https://mh-nexus.de/en/hxd/) — free Windows hex, disk and RAM editor (latest stable 2.5.0.0 from 2021; effectively unmaintained).
- [CyberChef](https://github.com/gchq/CyberChef) — browser-based encoding, crypto, compression, and data-analysis recipes.

## Debugging

- [x64dbg](https://github.com/x64dbg/x64dbg) — open-source Windows x86/x64 user-mode debugger. Replaces the whole OllyDbg family.
- [WinDbg](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/) — Microsoft debugger for Windows user/kernel mode, crash dumps and Time Travel Debugging.
- [GDB](https://www.sourceware.org/gdb/) — GNU native debugger with scripting and remote debugging.
- [LLDB](https://lldb.llvm.org/) — LLVM debugger, default on macOS/Xcode and for Swift/Rust.
- [GEF](https://github.com/hugsy/gef) — single-file GDB extension adding context views, heap inspection and exploit-dev commands.
- [pwndbg](https://github.com/pwndbg/pwndbg) — GDB/LLDB plugin with rich context, heap and memory views for RE/exploit dev.
- [Scylla](https://github.com/NtQuery/Scylla) — Windows x86/x64 import-table reconstruction for dumped PE files. Replaces ImpRec/LordPE.

## Dynamic instrumentation and runtime analysis

- [Frida](https://frida.re/) — dynamic instrumentation toolkit for hooking live processes on Android, iOS, and desktop.
- [objection](https://github.com/sensepost/objection) — Frida-powered runtime mobile exploration toolkit for Android and iOS.
- [r2frida](https://github.com/nowsecure/r2frida) — radare2 plugin that instruments local/remote processes via Frida using r2 commands.
- [System Informer](https://github.com/winsiderss/systeminformer) — deep Windows process, handle, service, and memory inspection (Process Hacker successor/rename).
- [Process Monitor](https://learn.microsoft.com/is-is/sysinternals/downloads/procmon) — real-time file, Registry, process, and thread activity on Windows.
- [Process Explorer](https://learn.microsoft.com/sysinternals/downloads/process-explorer) — handles, DLLs, and process tree inspection on Windows.
- [Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) — comprehensive Windows autostart and persistence locations.
- [Noriben](https://github.com/Rurik/Noriben) — Procmon wrapper producing filtered behavioral reports.
- [API Monitor](http://www.rohitab.com/apimonitor/) — Win32/COM API call tracing (long-unmaintained; last noted release v2-r13, 2013 — kept for reference only).

## Network and API analysis

- [Wireshark](https://www.wireshark.org/download.html) — packet capture and protocol analysis.
- [mitmproxy](https://mitmproxy.org/) — interactive, scriptable HTTP/HTTPS intercepting proxy.
- [Burp Suite](https://portswigger.net/burp) — web/API intercepting proxy and testing toolkit (Community free, Professional paid).
- [HTTP Toolkit](https://httptoolkit.com/) — one-click HTTP(S) interception for apps, browsers, and terminals.

## Android

- [jadx](https://github.com/skylot/jadx) — Dex/APK/AAB/XAPK to Java decompiler, CLI and GUI.
- [APKTool](https://github.com/iBotPeaches/Apktool) — decode and rebuild Android APK resources and smali.
- [baksmali/smali](https://github.com/baksmali/smali) — DEX assembler/disassembler (Google-maintained v3 fork; original JesusFreke repo archived).
- [Androguard](https://github.com/androguard/androguard) — Python toolkit and library for Android APK/DEX inspection, disassembly, and decompilation.
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) — automated static and dynamic security analysis for Android/iOS/Windows apps.
- [bundletool](https://github.com/google/bundletool) — Google's tool to build Android App Bundles and generate/install APK sets from them.
- [Magisk](https://github.com/topjohnwu/Magisk) — systemless root and Android customization suite, including Zygisk.
- [LSPosed](https://github.com/LSPosed/LSPosed) — Xposed-compatible ART hooking framework as a Zygisk module (v2.x core now private/closed-source with historical v1.9.2 archived; open-source successor fork is Vector).

## iOS and macOS

- [Hopper](https://www.hopperapp.com/) — commercial macOS/Linux disassembler, decompiler, and debugger with strong Mach-O/ObjC/Swift support.
- [class-dump](https://github.com/nygard/class-dump) — generates Objective-C headers from Mach-O files (unmaintained since 2019, no Swift support; `ipsw class-dump` is the maintained alternative named in current results).
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) — automated static and dynamic security analysis for Android/iOS/Windows apps.
- [objection](https://github.com/sensepost/objection) — Frida-powered runtime mobile exploration toolkit for Android and iOS.

## Frameworks and game engines

- [blutter](https://github.com/worawit/blutter) — Flutter/Dart AOT snapshot analysis for Android arm64 `libapp.so` via a compiled Dart runtime.
- [reFlutter](https://github.com/Impact-I/reFlutter) — Flutter reverse-engineering framework using a patched engine for repacking, traffic interception, and Dart function dumping.
- [hermes-dec](https://github.com/P1sec/hermes-dec) — disassembles and decompiles React Native Hermes bytecode (HBC) to pseudo-JavaScript.
- [Il2CppDumper](https://github.com/Perfare/Il2CppDumper) — restores Unity IL2CPP dummy DLLs, `dump.cs`, and IDA/Ghidra scripts from binary + `global-metadata.dat` (not archived, but last release 2024 and documented Unity support ends at 2022.2).
- [Cpp2IL](https://github.com/SamboyCoding/Cpp2IL) — work-in-progress reversal of Unity IL2CPP builds back toward managed DLLs.
- [AssetStudio](https://github.com/Perfare/AssetStudio) — explores, extracts, and exports Unity assets and AssetBundles (archived January 2023, support ends at Unity 2022.1; maintained forks exist, e.g. Razviar/assetstudio).
- [FModel](https://github.com/4sval/FModel) — Unreal Engine 4/5 archive explorer for browsing, previewing, and exporting packages and assets.
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) — injectable Lua/C++ scripting system, SDK generator, and live property editor for UE4/5 games.
- [dnSpyEx](https://github.com/dnSpyEx/dnSpy) — .NET debugger and assembly editor/decompiler (unofficial maintained continuation; original dnSpy archived).
- [ILSpy](https://github.com/icsharpcode/ILSpy) — cross-platform .NET assembly browser and C# decompiler with PDB/ReadyToRun support.

## Symbolic execution and emulation

- [angr](https://github.com/angr/angr) — Python symbolic/concolic execution and binary analysis framework.
- [Z3](https://github.com/Z3Prover/z3) — Microsoft SMT solver for constraint solving in analysis/deobfuscation.
- [Unicorn Engine](https://github.com/unicorn-engine/unicorn) — lightweight multi-architecture CPU emulator library, no OS layer.
- [Qiling](https://github.com/qilingframework/qiling) — OS-aware binary emulation framework built on Unicorn (loader, syscalls, rootfs).
- [Triton](https://github.com/JonathanSalwan/Triton) — dynamic binary analysis library with symbolic execution, taint analysis and AST semantics (C++/Python).

## Malware analysis, forensics, documents, YARA

- [REMnux](https://remnux.org/) — free Linux toolkit/VM of curated malware-analysis and reversing tools.
- [CAPE Sandbox](https://github.com/kevoreilly/CAPEv2) — self-hosted sandbox with payload/config extraction (Cuckoo-derived; Cuckoo itself archived 2021).
- [Volatility 3](https://github.com/volatilityfoundation/volatility3) — memory-forensics framework for RAM images.
- [FakeNet-NG](https://github.com/mandiant/flare-fakenet-ng) — FLARE fake network services for isolated detonation.
- [INetSim](https://www.inetsim.org/) — simulated Internet services for lab analysis (low-maintenance).
- [FLOSS](https://github.com/mandiant/flare-floss) — FLARE extraction/deobfuscation of static, stack, tight, and decoded strings.
- [capa](https://github.com/mandiant/capa) — FLARE capability identification in executables and sandbox reports.
- [YARA](https://github.com/VirusTotal/yara) — pattern-matching rules for identifying/classifying samples (maintenance mode; newer development in YARA-X).
- [yarGen](https://github.com/Neo23x0/yarGen) — generates YARA rules from sample strings minus goodware strings.
- [oletools](https://github.com/decalage2/oletools) — Python tools for OLE/Office/RTF document analysis.
- [Didier Stevens Suite](https://github.com/DidierStevens/DidierStevensSuite) — pdfid, pdf-parser, oledump, and related document/triage scripts.

## Books

- [Reverse Engineering for Beginners](https://beginners.re/main.html) — Dennis Yurichev, free book on assembly and reversing fundamentals.
- [Practical Reverse Engineering](https://play.google.com/store/books/details/Practical_Reverse_Engineering_x86_x64_ARM_Windows_?id=f-vOAgAAQBAJ&hl=en_US) — Dang, Gazet & Bachaalany (Wiley), x86/x64/ARM, Windows kernel and obfuscation.
- [Practical Malware Analysis](https://nostarch.com/releases/malware_release.html) — Sikorski & Honig (No Starch Press), hands-on lab-based malware dissection.
- [The IDA Pro Book, 2nd Edition](https://nostarch.com/releases/idapro2_release.html) — Chris Eagle (No Starch Press), IDA from basics to advanced automation.
- [The Ghidra Book, 2nd Edition](https://nostarch.com/node/831) — Kara Nance & Chris Eagle (No Starch Press), fully revised guide to the Ghidra platform.
- [Windows Internals, Part 1, 7th Edition](https://www.microsoftpressstore.com/store/windows-internals-part-1-system-architecture-processes-9780133986488) — Yosifovich, Ionescu, Russinovich & Solomon (Microsoft Press), Windows 10/Server 2016 internals.
- [Hacking: The Art of Exploitation, 2nd Edition](https://Nostarch.Com/releases/hacking2e_release.html) — Jon Erickson (No Starch Press), low-level exploitation fundamentals.
- [The Art of Memory Forensics](https://www.ellibs.com/book/9781118825044/the-art-of-memory-forensics-detecting-malware-and-threats-in-windows-linux-and-mac-memory) — Ligh, Case, Levy & Walters (Wiley), Windows/Linux/Mac memory analysis.
- [iOS Application Security](https://www.penguinrandomhouse.com/books/565529/ios-application-security-by-david-thiel/) — David Thiel (No Starch Press), finding and fixing iOS app flaws.
- [Android Security Internals](https://nostarch.com/node/292) — Nikolay Elenkov (No Starch Press), Android security architecture in depth.

## Courses

- [OpenSecurityTraining2](https://p.ost2.fyi/courses) — free structured courses on architecture, debugging, reversing and firmware.
- [RPISEC Modern Binary Exploitation](https://github.com/RPISEC/MBE) — RPISEC course materials and labs on binary exploitation and reversing.
- [RPISEC Malware Analysis](https://github.com/RPISEC/Malware) — RPISEC course materials built around Practical Malware Analysis; samples are real malware, handle in an isolated lab.
- [Lena's Reversing for Newbies](https://forum.tuts4you.com/files/file/1307-lenas-reversing-for-newbies/) — 40 beginner tutorials on patching, unpacking and reversing Windows binaries.
- [SANS FOR610: Reverse-Engineering Malware](https://www.sans.org/cyber-security-courses/reverse-engineering-malware-ai-assisted-analysis) — SANS instructor-led/self-paced course, prepares for GIAC GREM.

## Practice

- [Flare-On Challenge](https://flare-on.com/) — Mandiant's annual single-player reverse-engineering CTF, past challenges published for practice.
- [crackmes.one](https://CrackMes.one/faq) — community crackmes and writeups, successor to crackmes.de.
- [Reverse Engineering Challenges](http://challenges.re/) — Dennis Yurichev's graded exercises, from assembly listings to black-box problems.
- [pwn.college](https://pwn.college/) — Arizona State University's free hands-on cybersecurity dojo, belt-ranked challenges.
- [xchg rax,rax](https://www.xorpd.net/pages/xchg_rax/snip_25.html) — xorpd's 0x40 advanced x86-64 assembly riddles, not for beginners.
- [Malware Traffic Analysis](http://www.malware-traffic-analysis.net/) — Brad Duncan's infection-traffic writeups, pcaps and exercises; samples are real malware, lab only.

## What changed versus the 2019 originals

| 2019 entry | 2026 status |
|---|---|
| OllyDbg + 5 variants | Dropped; x64dbg is the successor |
| PEiD | Dropped; Detect It Easy covers it |
| Process Hacker | Renamed System Informer |
| Cuckoo Sandbox | Archived 2021; CAPE is the maintained line |
| dnSpy | Archived; dnSpyEx is the maintained continuation |
| dex2jar / Bytecode Viewer Android flow | Superseded by jadx + baksmali/smali v3 |
| JPEXS Flash Decompiler | Dropped; Flash is dead |
| qira | Dropped; Unicorn/Qiling cover emulation |
| crackmes.de | Succeeded by crackmes.one |
| YARA docs v3.4.0 | YARA in maintenance mode; YARA-X is where development moved |
| Android section with 6 tools | Expanded: APKiD, Androguard, MobSF, bundletool, Magisk, LSPosed, Frida/objection |
| No framework tooling | Added Flutter (blutter, reFlutter), Hermes (hermes-dec), Unity IL2CPP (Il2CppDumper, Cpp2IL), Unreal (FModel, UE4SS) |
| Live-malware collections (VirusShare, MalShare, vxvault, malwr) | Not linked; use REMnux/CAPE lab workflow instead |
| kalitut "top books" footer | Dropped as blog promotion |

## Unverified / not included

- frida-tools canonical URL was not returned verbatim by search, so it is
  named here without a link rather than guessed.
- BAP was skipped in verification and is not listed.
- alphaSeclab's thousands of individual plugin/post links were not carried
  over; its taxonomy (platform sections, per-tool plugin sections, DBI
  section) shaped this list's structure instead. The full 2019 collection
  remains at the source repo for archaeology.
