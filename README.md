# low-noise-detections

**A detection isn't finished until it stays quiet.**

Detection-as-code where every rule ships with two recordings: an attack it must catch and normal
activity it must ignore. Both are checked automatically on every change.

> [!NOTE]
> **Status: concept, in development (started December 2026).** This repository currently holds
> the design and an interactive demo. The rules, recordings and test pipeline are being built
> over the following weeks, and this page will be replaced by results as each stage lands.

**[See the interactive demo →](https://xkazumasatox.github.io/low-noise-detections/)**

## Why

Most public detection rules prove one thing: that they fire on the attack. In a security
operations center the harder problem is the rule that also fires on a user opening Magnifier, or
on the IT team doing its job. Analysts learn to close those alerts without reading them, and a
rule that gets closed without reading is worse than no rule.

I work in a SOC at a managed security services provider. Reviewing a month of alerts closed as
false positives, and fixing the rules behind them, cut alert noise by about 60%. This project
turns that review into something repeatable: the false positive becomes a test, so the noise
cannot come back unnoticed.

## How it will work

```mermaid
flowchart LR
    A[Sigma rule] --> B{Attack recording:<br/>does it match?}
    B -- no --> X[Fail]
    B -- yes --> C{Normal activity:<br/>does it stay quiet?}
    C -- no --> X
    C -- yes --> D[Convert to Splunk search]
    D --> E[Rebuild coverage map]
```

| Step | What happens | Tool |
|---|---|---|
| Write | The rule is written once, in a vendor-neutral format | Sigma |
| Catch | It runs against a recorded attack and must match | Zircolite, public attack datasets |
| Stay quiet | It runs against recorded normal activity and must match nothing | Zircolite, recordings made with Sysmon |
| Convert | It becomes a Splunk search | pySigma, Splunk backend |
| Map | MITRE ATT&CK coverage is rebuilt from the rules that passed | Python |

All of it runs in GitHub Actions on every push.

## Rules

Each rule starts from a false-positive pattern I have tuned in production, rewritten from scratch
against public references.

| Detection | MITRE ATT&CK | False positive it is tested against | Status |
|---|---|---|---|
| Accessibility feature abuse | T1546.008 | A user opening Magnifier or Narrator | Drafted |
| Named-pipe privilege escalation | T1134.001 | Files and folders named "echo" or "pipe" | Drafted |
| PsExec outside approved use | T1569.002 | The IT team and remote management tools | Drafted |
| Encoded PowerShell | T1059.001 | Software deployment and admin scripts | Planned |
| Office application starting a shell | T1204.002 | Legitimate macros and add-ins | Planned |
| Scheduled task creation | T1053.005 | Patching and software installers | Planned |
| New service install | T1543.003 | Software installers and updaters | Planned |

## Roadmap

**Week 1: one rule, end to end**
- [ ] First rule in Sigma
- [ ] Attack recording and normal-activity recording
- [ ] Test runner
- [ ] Splunk conversion
- [ ] GitHub Actions checks

**Week 2: breadth**
- [ ] Seven more rules, each with both recordings
- [ ] A write-up per rule: the noisy version, the cause, the fix

**Week 3: reporting**
- [ ] MITRE ATT&CK coverage map
- [ ] Noise report: rank rules by false-positive rate from an alert export

## Ground rules

- Nothing here comes from, or identifies, any employer or client environment.
- Attack recordings come from public datasets, credited with their licence.
- Normal-activity recordings are made on my own test machine.

## Related

- [phishing-triage](https://github.com/xkazumasatox/phishing-triage): command-line phishing
  triage that maps findings to MITRE ATT&CK.
