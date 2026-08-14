# Bounded graph mode

Use this reference only after recon identifies real independent work. Do not turn every workflow step into a subagent.

## Decision

Stay in one loop when there is one likely validation path or each probe depends on the previous result. Use a graph when two or more units can start from the same APK/artifact set and neither needs the other worker's output.

Examples of valid fan-out:

- manifest/exported-component triage, resources/string triage, and native-library triage;
- an APK static path and a supplied PCAP/artifact path;
- two independent suspected validation paths discovered in static analysis.

Examples of invalid fan-out:

- one worker decompiles while another must decide from that decompilation;
- one worker reconstructs a candidate while another needs that exact candidate to test it;
- several workers all hook or edit the same runtime method.

## Topology and limits

```text
Recon owner
  -> independent discovery workers (maximum 3)
  -> evidence merge owner
  -> one focused hypothesis/probe loop
  -> fresh flag verifier
  -> writeup
```

Set limits before dispatch: maximum three workers, concurrency three, two waves, one retry each. Do not use a multi-writer graph unless files are isolated; CTF discovery should normally be read-only.

## Worker briefs

Give each worker one boundary. Good briefs include:

- “Map exported components, deep links, and intent extras. Return only reachable components and evidence locations.”
- “Trace `lib/arm64-v8a/*.so` from JNI registration to comparisons or transformations. Do not inspect network code.”
- “Inspect the supplied PCAP for challenge-relevant hostnames, requests, and candidate encoded values. Do not alter files.”

Require this return contract:

```yaml
claim: ""
evidence: "command output, symbol, method, or file path"
confidence: low|medium|high
recommended_route: "mobile loop or named companion skill"
next_probe: ""
```

## Merge and verification

The merge owner keeps a short evidence table, drops duplicate findings, and chooses one next hypothesis. Do not forward raw JADX output, full logcat streams, or worker transcripts.

Use a fresh verifier only after a candidate flag exists. The verifier must reproduce the algorithm, app check, or challenge-provided success condition from artifacts and commands. A worker claim alone is not verification.
