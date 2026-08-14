---
name: mobile-ctf
description: Analyze authorized Android mobile CTF challenges and APKs to locate, reconstruct, and verify flags. Use for APK reconnaissance, JADX/apktool/smali review, Frida or ADB runtime evidence, JNI/native reversing, API and deep-link testing, local-storage inspection, and concise CTF writeups. Selectively apply companion CTF skills and a bounded evidence graph for independent reverse, crypto, web, pwn, or forensics paths when evidence warrants them.
---

# Mobile CTF

Work only on APKs, emulators, devices, endpoints, and accounts explicitly supplied or authorized for the challenge. Keep testing scoped to flag discovery; do not attack third-party systems or attempt persistence, credential theft, or service disruption.

## Route specialist work by evidence

Keep this skill as the primary Android investigation loop. Do not treat it as a closed playbook: choose a companion CTF skill only after recon or runtime evidence establishes its boundary, then bring its findings back here for candidate-flag verification.

- Use `ctf-reverse` for heavy obfuscation, DEX/native reversing, dynamic loading, anti-debugging, or anti-analysis logic.
- Use `ctf-crypto` after locating a cryptographic transformation, custom encoding, key derivation, PRNG, or signature check that blocks reconstruction.
- Use `ctf-web` for an authorized challenge API, HTTP backend, authentication flow, or WebView/JavaScript bridge.
- Use `ctf-pwn` only if the native path has a real memory-corruption primitive and exploitation is necessary.
- Use `ctf-forensics` for supplied PCAPs, memory dumps, disk images, or artifact sets that accompany the APK.
- Use `ctf-writeup` after the flag is verified when a standardized competition submission is needed.

Skip a companion skill when the evidence does not require it. For example, an offline Java flag check normally stays within this skill; a native method with a custom cipher may route through `ctf-reverse` and then `ctf-crypto`.

## Use bounded graph mode only when justified

Default to one investigation loop: most APK paths are sequential because the next probe depends on the current hypothesis. Enter bounded graph mode only when recon identifies at least two independent paths or supplied artifacts, such as exported components plus a native library, or an APK plus a PCAP.

Before fan-out, declare the worker input, expected evidence, stop condition, and a real dependency. Use at most three read-only discovery workers, concurrency three, two waves, and one retry per worker. Keep one merge owner; workers must not edit the same APK, hook script, or writeup.

Use this compact worker return contract; store large decompilations, logs, and scripts as files and return paths rather than pasting them into context:

```yaml
claim: ""
evidence: "command output, symbol, method, or file path"
confidence: low|medium|high
recommended_route: "mobile loop or named companion skill"
next_probe: ""
```

Merge only evidence that changes the hypothesis. Run one focused execution loop after merging. Before declaring a flag, use a fresh verifier to reproduce the transformation or challenge success condition without relying on the discovery workers' prose. Read [references/bounded-graph.md](references/bounded-graph.md) when graph mode is justified.

## Start an evidence log

Create a small working note before changing anything. Record the APK hash, package/version, tools and versions, emulator/device state, commands, observations, hypotheses, candidate flags, and validation result. Preserve exact method names, component names, URLs, and relevant log lines.

## Follow the investigation loop

1. **Recon.** Inspect `AndroidManifest.xml`, package structure, resources/assets, certificates, permissions, exported components, deep links, and readable strings. Identify the app ID, launch activity, SDK levels, native libraries, network-security configuration, and obfuscation indicators.
2. **Static analysis.** Use JADX for Java/Kotlin control flow and apktool/smali where decompilation is incomplete. Search case-insensitively for `flag`, `ctf`, `secret`, `token`, `verify`, `check`, `decrypt`, `cipher`, `base64`, `xor`, `root`, `debug`, `jni`, `native`, `http`, and likely flag formats. Trace from input or an exported entry point to the comparison, transformation, or success UI.
3. **State a falsifiable hypothesis.** Write the suspected path and what evidence would prove or disprove it, for example: “`FlagVerifier.verify()` receives the decoded user input and returns true only for the flag.” Do not equate an interesting string with a solved flag.
4. **Choose the path-specific probe.**
   - Java/Kotlin: instrument the narrowest relevant method with Frida; log arguments, return value, and derived values.
   - JNI/native: map Java declarations to `.so` exports or `RegisterNatives`, then use strings and a native decompiler to trace validation/decryption.
   - Network/API: inspect only challenge traffic with a proxy or application logs; reproduce a request only when it remains inside the authorized environment.
   - Intent/component: enumerate exported entry points and exercise exact actions, extras, and deep links with `adb shell am`; record observed behavior.
   - Storage: inspect app-scoped SharedPreferences, SQLite, files, and caches through approved emulator/device access.
   - No static lead: run the normal app flow and use logcat/Frida to discover dynamic code paths, then return to the hypothesis.
5. **Collect runtime evidence.** Prefer observing real inputs and outputs over bypassing a check. If a bypass is necessary to inspect a gated CTF path, label it clearly and independently verify the extracted candidate.
6. **Extract and verify.** Reconstruct the candidate deterministically. Verify it with the app’s intended checker, a locally reproduced algorithm, or a challenge-provided success condition. If verification fails, update the hypothesis and repeat.

## Work efficiently

- Begin broad, then narrow: manifest/resources/strings → call graph → one focused runtime probe.
- Treat decompiler output as a hypothesis. Cross-check suspicious code in smali or runtime behavior.
- Preserve encoding and byte boundaries; record charset, IV/key material, padding, endianness, and intermediate values for transformations.
- Avoid indiscriminate hooks or massive dumps. Instrument one method or boundary at a time and redact unrelated sensitive data in the writeup.
- If a required tool is missing, report the exact missing prerequisite and continue with available static or dynamic alternatives.

## Deliverable

Return either a verified flag or evidence-backed next steps. For a solved task, write: challenge and APK identity; initial clue; the exact validation/decryption path; commands or hook behavior sufficient to reproduce it; candidate and verification evidence; and one reusable lesson/pattern. Never fabricate a flag or claim verification that did not occur.

## Reference

Read [references/android-ctf-playbook.md](references/android-ctf-playbook.md) when concrete command patterns, JNI triage, Frida hook skeletons, or a writeup outline is needed. Read [references/tool-checklist.md](references/tool-checklist.md) when choosing, installing, or preflighting tools.
