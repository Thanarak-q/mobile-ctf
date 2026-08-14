# Mobile CTF tool checklist

Use this as a portable checklist for the `mobile-ctf` workflow. Install only the tools required by the challenge path; companion CTF skills add techniques, not mandatory tool dependencies.

## Required baseline

- **Java 17+** — Run JADX, apktool, and Ghidra.
- **JADX CLI and GUI** — Decompile APK/Dex, search code, and trace usages.
- **apktool** — Decode APK resources and inspect/rebuild smali.
- **Android SDK Build Tools** — `aapt`/`aapt2`, `apksigner`, and `zipalign`.
- **ADB / Android Platform Tools** — Install APKs, use `logcat`, start intents, and communicate with a device.
- **Android emulator or authorized test device** — Provide runtime evidence.
- **Frida host tools** — `frida` and `frida-ps` for runtime instrumentation.
- **Frida server or Frida Gadget** — Use on the authorized target when its access model requires it; match the host Frida version and target ABI.
- **Ghidra** — Analyze JNI/native `.so` libraries.
- **SQLite CLI** — Inspect app databases.
- **Binutils** — At minimum `strings`, `readelf`, and `objdump` for native triage.
- **Archive tools** — `unzip` and `zip` for APK inspection.

## Choose one network proxy

- **Burp Suite**, or
- **mitmproxy**

Use only with authorized challenge traffic. A proxy may require a test emulator/device certificate setup; do not weaken security controls on unrelated devices.

## Optional, evidence-driven tools

- **Ghidra MCP** — Connect an agent workflow to Ghidra; it does not replace Ghidra itself.
- **radare2** — Additional native disassembly and quick triage.
- **Objection** — Frida convenience commands.
- **apk-mitm** — Test-app certificate/pinning workflow.
- **Uber APK Signer** — Re-sign a modified challenge APK.
- **Flutter / Unity / React Native tooling** — Install only after identifying that framework.

## Preflight

```bash
java --version
jadx --version
apktool --version
adb version
frida --version
frida-ps --version
ghidraRun
sqlite3 --version
strings --version
```

Before pushing Frida server, verify the target ABI and server/client version:

```bash
adb shell getprop ro.product.cpu.abi
frida --version
```
