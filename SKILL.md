---
name: config-trace
description: Diagnose configuration that appears ignored or overridden by tracing a named setting from sources through launch and runtime evidence, with credential-safe reporting.
license: MIT
---

# Config Trace

Explain which configuration value is effective, where it came from, and how that was established. Match the user's language. Separate configuration intent, precedence rules, process inheritance, and observed behavior.

## Define the discrepancy

Identify the product/version, named setting, intended value, observed behavior, launcher, and relevant process/environment. Use supplied artifacts and scoped project configuration before requesting more information.

Limit collection to the named setting and its immediate resolution path. Do not dump the entire environment, credential stores, shell history, unrelated dotfiles, or other processes' secrets.

Use [references/provenance.md](references/provenance.md) to organize evidence and avoid unsupported precedence assumptions.

## Reconstruct resolution

Inspect relevant candidates such as defaults, project/user config, environment, launcher arguments, wrapper scripts, container manifests, service-manager configuration, and runtime overrides. These are candidate sources, not a universal precedence order.

For each source record:
- Product-specific key and scope.
- A redacted value summary or presence indicator.
- Evidence locator, collection method, and applicable process/version.
- The precedence rule and its basis in current official docs, source code, or a controlled experiment.
- Whether the process could have inherited a stale value.

Two files containing the same key do not establish which one wins. An interactive shell's current environment does not establish a running GUI/service process's environment.

Read only the relevant portion of launch configuration. Never print or copy tokens, passwords, private keys, cookies, authorization headers, URL userinfo, or sensitive query parameters. A supposedly harmless endpoint may identify a private organization: use a local alias in shareable reports.

## Verify runtime behavior

Prefer an existing effective-config command, sanitized startup log, process-specific observation, or bounded probe to the user's intended authorized endpoint. Do not send credentials or payloads to an unverified destination to discover where traffic goes.

Distinguish:
- What the application resolves.
- What the client transport sends.
- Whether proxy, DNS, redirect, cache, or a downstream service changes the observed destination/result.

Inspect proxy and bypass settings only when evidence implicates transport. Their precedence and matching depend on the actual client. Do not globally disable proxies, change DNS, edit system trust, or weaken TLS verification as a generic repair.

If runtime inspection is unavailable, report **candidate effective value** and the remaining discriminating check. File inspection alone is not runtime proof.

## Correct and recheck

When a change is within scope, modify the narrowest owning source. Explain any required process restart or reload before performing a disruptive action; use authorization already established by the task.

Recheck the exact symptom with the same observation method and inspect the diff. Preserve unrelated configuration and credentials. Stop rather than cycling through speculative changes when the next check needs unavailable access.

## Deliver

Provide a short provenance table, established cause or ranked hypotheses with evidence, minimal correction, verification actually run, and remaining unknowns. Use relative source locators or redacted aliases in public output. Keep raw diagnostic artifacts private.
