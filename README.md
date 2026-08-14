# Mobile CTF

`mobile-ctf` is a portable Agent Skill for authorized Android CTF challenges. It owns the Android investigation loop: APK recon, static and runtime evidence, hypothesis updates, flag reconstruction, and verification.

It is an orchestrator, not a replacement for every specialist technique. When evidence shows that the challenge becomes a reverse-engineering, crypto, web, pwn, forensics, or writeup problem, it routes that subproblem to the matching companion skill and brings the result back to verify the candidate flag.

## Contents

```text
mobile-ctf/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── android-ctf-playbook.md
    └── tool-checklist.md
```

## Scope

Use only with APKs, emulators, devices, endpoints, and accounts explicitly authorized for a CTF, lab, or other permitted assessment.

## Install with the Skills CLI

Install Mobile CTF for Codex and Claude Code:

```bash
npx --yes skills add Thanarak-q/mobile-ctf --global \
  --agent codex --agent claude-code --yes
```

Preview the skill before installing:

```bash
npx --yes skills add Thanarak-q/mobile-ctf --list
```

To install into the current project instead of globally, omit `--global`.

## Manual install

Clone the repository first:

```bash
git clone https://github.com/Thanarak-q/mobile-ctf.git
cd mobile-ctf
```

### Codex

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills/mobile-ctf"
cp -R SKILL.md agents references "${CODEX_HOME:-$HOME/.codex}/skills/mobile-ctf/"
```

### Claude Code

```bash
mkdir -p "$HOME/.claude/skills/mobile-ctf"
cp -R SKILL.md agents references "$HOME/.claude/skills/mobile-ctf/"
```

### Project-local universal Agent Skills

```bash
mkdir -p .agents/skills/mobile-ctf
cp -R /path/to/mobile-ctf/. .agents/skills/mobile-ctf/
```

Restart the target agent after installation.

## Install companion CTF skills

Mobile CTF owns the Android workflow, but it deliberately delegates specialized techniques. Install [ljagiello/ctf-skills](https://github.com/ljagiello/ctf-skills) so the agent can use its reverse engineering, crypto, web, pwn, forensics, and writeup skills when evidence requires them:

```bash
npx --yes skills add ljagiello/ctf-skills --global \
  --agent codex --agent claude-code --yes
```

If you install manually, clone the companion repository and copy its individual skill folders to the same agent skill directory used above.

`mobile-ctf` uses these only when evidence warrants them:

| Evidence | Companion skill |
| --- | --- |
| Obfuscation, dynamic loading, JNI/native, anti-analysis | `ctf-reverse` |
| Custom crypto, PRNG, key derivation, signature verification | `ctf-crypto` |
| Challenge API, WebView bridge, HTTP backend | `ctf-web` |
| Confirmed native memory corruption | `ctf-pwn` |
| PCAP, memory dump, disk image, or supplied artifact set | `ctf-forensics` |
| Verified solve requiring a competition submission | `ctf-writeup` |

## Tooling

Read [the portable tool checklist](references/tool-checklist.md) before a competition or lab. The baseline covers JADX, apktool, Android SDK tools, ADB, a test device/emulator, Frida, Ghidra, SQLite, native triage tools, and a proxy.

## Use

Provide the APK and scope, then ask:

```text
Use $mobile-ctf to analyze this authorized Android CTF APK. Keep an evidence log and return a verified flag or the next evidence-backed hypothesis.
```

## Workflow

```text
APK → recon → static analysis → hypothesis → targeted probe
    → runtime evidence → verify hypothesis → reconstruct candidate
    → verify flag → writeup
```

If static analysis finds no lead, run the normal app flow and use ADB/logcat/Frida to discover a dynamic path before updating the hypothesis.
