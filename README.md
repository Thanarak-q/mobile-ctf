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
    ├── bounded-graph.md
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

```mermaid
flowchart TD
    A["Start: ได้ APK"] --> B["Recon"]

    B --> B1["AndroidManifest"]
    B --> B2["APK Structure"]
    B --> B3["Strings / Assets / Resources"]

    B1 --> C["Static Analysis"]
    B2 --> C
    B3 --> C

    C --> C1["JADX"]
    C --> C2["apktool / Smali"]
    C --> C3["Search: flag / secret / verify / decrypt / native"]

    C1 --> V{"มี 2+ paths/artifacts ที่อิสระไหม"}
    C2 --> V
    C3 --> V

    V -- "ไม่" --> D{"เจอ path น่าสงสัยไหม"}
    V -- "ใช่" --> W1["Worker 1: Components / Deep Links"]
    V -- "ใช่" --> W2["Worker 2: Native / JNI"]
    V -- "ใช่" --> W3["Worker 3: Artifact / Network path"]
    W1 --> X["Merge concise evidence"]
    W2 --> X
    W3 --> X
    X --> D

    D -- "ไม่เจอ" --> E["Runtime Analysis: Frida / ADB / logcat"]
    D -- "เจอ" --> F["สร้าง Hypothesis"]

    F --> G{"Path อยู่ตรงไหน"}

    G -- "Java/Kotlin" --> H["Hook Method ด้วย Frida"]
    G -- "JNI/Native" --> I["Ghidra / strings / JNI"]
    G -- "Network/API" --> J["Burp / mitmproxy"]
    G -- "Intent/Component" --> K["ADB / am start / Deep Link"]
    G -- "Storage" --> L["SharedPreferences / SQLite / Files"]

    H --> M["เก็บ Runtime Evidence"]
    I --> M
    J --> M
    K --> M
    L --> M
    E --> M

    M --> N{"Hypothesis ถูกไหม"}

    N -- "ไม่" --> O["Update Hypothesis"]
    O --> F

    N -- "ใช่" --> P["Extract / Reconstruct Candidate Flag"]

    P --> Q{"Verify ได้ไหม"}

    Q -- "ไม่" --> O
    Q -- "ใช่" --> R["FLAG FOUND"]

    R --> S["เขียน Writeup"]
    S --> T["Lessons Learned / Pattern"]
```

Use subagents only at the graph decision in this flow: maximum three read-only workers, then merge concise evidence before creating or changing a hypothesis. At any node, select a companion CTF skill only when the evidence warrants it. See [bounded graph mode](references/bounded-graph.md) for worker limits and the evidence contract.
