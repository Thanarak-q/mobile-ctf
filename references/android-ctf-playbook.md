# Android CTF playbook

Use commands only in an authorized CTF/lab environment. Substitute placeholders deliberately and capture outputs in the evidence log.

## Recon

```bash
sha256sum challenge.apk
apkanalyzer manifest print challenge.apk
apkanalyzer apk summary challenge.apk
unzip -l challenge.apk
strings -a -n 5 challenge.apk | rg -in 'flag|ctf|secret|verify|decrypt|native|https?'
jadx-gui challenge.apk
apktool d -f challenge.apk -o decoded
```

Inspect `decoded/AndroidManifest.xml`, `res/values/strings.xml`, `assets/`, `res/raw/`, `lib/*/*.so`, and `network_security_config.xml`. In JADX, begin with the launch activity and all exported components, then use “Find usage” to follow data toward comparisons and success branches.

## Dynamic triage

```bash
adb devices
adb install -r challenge.apk
adb shell monkey -p com.example.challenge 1
adb logcat -c
adb logcat | rg -i 'challenge|flag|verify|exception'
adb shell am start -W -n com.example.challenge/.MainActivity
adb shell am start -W -a android.intent.action.VIEW -d 'ctf://example/path'
adb shell run-as com.example.challenge ls -la files shared_prefs databases
```

Only use `run-as` if the supplied debug/lab app allows it. Do not relax device security controls merely to access unrelated data.

## Focused Frida hook skeleton

Adapt the class, overload, and argument types from the APK; avoid leaving a generic broad hook running.

```javascript
Java.perform(function () {
  const Verifier = Java.use('com.example.challenge.FlagVerifier');
  Verifier.verify.overload('java.lang.String').implementation = function (input) {
    const result = this.verify(input);
    console.log('[verify] input=' + input + ' result=' + result);
    return result;
  };
});
```

Run with the package ID recorded in recon:

```bash
frida -U -f com.example.challenge -l hook.js
```

If no method overload matches, enumerate the actual overloads in JADX or with Frida and hook the narrowest one. A return-value override is diagnostic only; it is not flag verification.

## Native/JNI triage

1. Locate `System.loadLibrary`, `external`/`native` method declarations, and `JNI_OnLoad`.
2. Match `Java_package_Class_method` exports or `RegisterNatives` tables to the Java method.
3. Search the matching `.so` for strings, constants, comparison functions, crypto calls, and encoded data.
4. Trace byte transformations end-to-end in Ghidra (or reproduce them locally) and compare against runtime arguments/results.

## Writeup outline

```text
Title / APK SHA-256 / package / version
Scope: authorized CTF environment
Recon clue:
Hypothesis:
Static path:
Runtime evidence:
Reconstruction:
Verification:
Flag:
Lesson learned:
```
