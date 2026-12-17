---
name: reverse-engineering
description: Reverse engineer, patch, mod, audit, port, or build tools for apps and games on Android, iOS, Windows, Linux, macOS, Electron/Tauri, web, Unity, Unreal, Flutter, and React Native. Use for APK/IPA/EXE/ELF/Mach-O triage, DEX/smali and native analysis, Frida hooking, rebuilding and signing, trainers/overlays/save editors, API and protocol recovery, and clean reimplementation.
---

# Reverse Engineering Skill

## First move, every time

1. Read `AGENTS.md` in the workspace root (or `~/.gemini/AGENTS.md` globally)
   and follow its prime directives: no invented app data, honest status,
   complete over partial, verified over plausible, preserve the original.
2. Fingerprint the target before analysis and state which fingerprint lines
   are still unknown. Never assume Hame's device, account, server, or intent.
3. Pick the approach from the goal: understand, patch, extract, audit, port,
   or build a tool. If Hame named the app and the goal, start immediately —
   intake first, questions after. State the chosen architecture in one
   sentence, plus what fact would make you switch.

## Tool selection

Use `references/toolchain-2026.md` in this skill folder for the verified
2026 toolchain with links and maintenance status. Quick defaults:

- Android static: jadx (decompile), APKTool (resources/smali rebuild),
  baksmali/smali (bytecode truth), APKiD (packer/obfuscator ID),
  Androguard (scripted DEX/APK analysis), bundletool (AAB/APKS splits).
- Android dynamic: Frida + objection (hooking), Magisk + LSPosed (ART
  hooking modules), MobSF (automated audit).
- Native static: Ghidra (default), IDA Pro, Binary Ninja, radare2/Rizin +
  Cutter, Hopper (Mach-O/ObjC/Swift), Detect It Easy (triage), LIEF/pefile
  (format parsing and patching), ImHex (structured hex editing).
- Debugging: x64dbg (Windows user-mode), WinDbg (kernel/dumps), GDB + GEF or
  pwndbg (Linux), LLDB (macOS/iOS), Scylla (import reconstruction).
- Frameworks: blutter + reFlutter (Flutter/Dart AOT), hermes-dec (React
  Native Hermes), Il2CppDumper + Cpp2IL (Unity IL2CPP), FModel + UE4SS
  (Unreal), dnSpyEx + ILSpy (.NET).
- Network: mitmproxy, Burp Suite, HTTP Toolkit, Wireshark.
- Symbolic/emulation: angr, Z3, Unicorn, Qiling, Triton.
- Malware/forensics: REMnux, CAPE Sandbox, Volatility 3, FLOSS, capa,
  YARA/yarGen, oletools, Didier Stevens Suite, CyberChef.

Verify installed tool versions with `--version`/`--help` before relying on
flags. If a tool is missing, install it or state the exact blocker; do not
silently substitute a weaker analysis and call it equivalent.

## Workflow

1. **Preserve.** SHA-256 the original, copy it read-only, work on copies.
2. **Triage.** Container, framework/engine, packer/obfuscator, native
   libraries, manifest/component surface, signing. Output the fingerprint.
3. **Static.** Decompile/disassemble the relevant layers. Confirm
   behavior-critical decompiler output against smali/bytecode or
   disassembly at every patch or hook site.
4. **Dynamic.** Confirm hypotheses at runtime where possible: Frida hooks
   logging real arguments, logcat, traffic capture, controlled experiments.
   Where no device/runtime exists, mark runtime claims ASSUMED.
5. **Modify.** Smallest change at the most durable layer: manifest/resource
   before smali, smali before native, config/flag flip before code rewrite.
   Record original bytes/code for every patch.
6. **Rebuild and sign.** Correct toolchain order (APK: rebuild → zipalign →
   apksigner with the schemes the target Android version needs), versionCode
   bump for update installs, same keystore preserved, split APKs handled as
   a set.
7. **Verify.** Install, launch, exercise the changed path and surrounding
   flows, watch for crashes. Label verification by kind: static, isolated,
   synthetic, or observed on device.
8. **Report.** RESULT / EVIDENCE / DELIVERABLE / REMAINING BLOCKER, exact
   commands and exit codes, evidence ledger for build-dependent values, and
   the shortest next verification step. Update HANDOFF.md if work remains.

## Hard rules

- Obfuscated names stay obfuscated in reports until a mapping is proven.
- Build-dependent values live in one named config or resolver with source,
  build, and validation before use.
- Unknown values are explicit and gated, never filled with plausible guesses.
- Secrets are reported by location and type only.
- Finish autonomously; involve Hame only for approval, codes only he has,
  payment, irreversible decisions, or missing access.
