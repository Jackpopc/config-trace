# Config Trace

> Explain the effective value, its origin, and the evidence behind it.

**English** · [简体中文](README.zh-CN.md) · [Skill instructions](SKILL.md) · [MIT](LICENSE)

A changed file does not guarantee a changed process. Config Trace follows one named setting through relevant files, launch sources, product-specific precedence, process inheritance, and runtime observations.

## When to use

- An endpoint or proxy change appears to have no effect.
- Shell, GUI, container, and service behavior disagree.
- A diagnosis needs to be shared without exposing credentials or private hosts.

## Install

```sh
npx skills add Jackpopc/config-trace
```

Alternatively, clone this repository into a skills directory supported by your agent. The repository root is the skill folder. Discovery and invocation depend on the host; no hooks, background services, telemetry, or bundled model access are installed.

## Quick start

In a host supporting explicit skill invocation:

```text
$config-trace
I changed the endpoint, but the running application still connects to the old service.
```

Provide the minimum relevant artifacts, using synthetic or redacted data where possible. The workflow follows the user's language and the capabilities actually available in the host. Use the host's equivalent invocation if dollar-prefixed skills are unsupported.

## How it works

| Stage | Action |
|---|---|
| Scope | Identify the setting, product/version, launcher, and discrepancy. |
| Trace | List candidate sources and establish the actual precedence rule. |
| Observe | Tie a sanitized effective value to the relevant process. |
| Correct | Change the owning source and recheck the original symptom. |

## Example outcome

A synthetic wrapper overrides an endpoint in a project file. Supplied product documentation establishes precedence, and an effective-config diagnostic confirms the running value.

```text
Project file: endpoint alias A
Launcher override: endpoint alias B
Runtime observation: alias B
Cause: established only after product rule and process evidence agree
```

This is an illustrative synthetic outcome, not an observed customer result or a model-performance claim.

## Deliverables

| Artifact | Contents |
|---|---|
| Provenance table | Source, applicability, redacted intent, and precedence basis. |
| Diagnosis | Verified cause or explicit hypotheses with discriminating checks. |
| Correction record | Minimal change and runtime recheck, or a bounded proposal. |

## Requirements and boundaries

Needs scoped access to relevant configuration and, for verified runtime conclusions, process-specific diagnostics or observations. No scanner or credential collector is bundled.

Configuration precedence depends on the exact product, version, launcher, and runtime. File contents alone do not establish runtime state.

Candidate sources are not a universal precedence order. Current shell variables do not establish a running process's environment. The workflow avoids raw environment dumps, secret values, TLS weakening, and speculative global proxy changes.

## Verification and evaluation

[evals/cases.json](evals/cases.json) provides six synthetic trigger and behavior cases with observable acceptance criteria. Evaluate them in fresh sessions against a no-skill baseline using the same model and tools. Record actual outcomes separately from expected checks. Cross-model behavioral evaluation has not been claimed.

[Provenance guide](references/provenance.md) · [Synthetic endpoint case](examples/endpoint.md)

## Privacy and authorization

Share only what the task requires. Redact credentials, personal identifiers, private hosts, local absolute paths, and sensitive screenshots or logs. Keep raw traces and generated reports out of public version control. Existing task authorization is preserved; the skill does not grant permission for unrelated external actions.

All examples in this repository are synthetic. Optional Python helpers use the standard library and do not make network requests.

## Contributing

Include a minimal redacted reproduction, expected versus observed behavior, and relevant host/tool versions. For instruction changes, update both READMEs and the affected evaluation cases. Avoid adding universal rules from a single unexplained failure.

Related: [skill-debugger](https://github.com/Jackpopc/skill-debugger) · [evidence-audit](https://github.com/Jackpopc/evidence-audit).

## License and attribution

Original instructions, examples, and helper code by [Jackpopc](https://github.com/Jackpopc), licensed under [MIT](LICENSE). Referenced methods, standards, tools, and trademarks retain their respective rights. No affiliation, endorsement, or certification is implied.
