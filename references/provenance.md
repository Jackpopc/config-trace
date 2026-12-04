# Configuration provenance

## Observation table

| Candidate source | Redacted intent | Applies to process? | Precedence evidence | Runtime confirmation |
|---|---|---|---|---|
| Project config | endpoint alias A | To establish | Product/version docs | Pending |
| Launcher environment | endpoint alias B | Observed at launch | Product/version docs | Pending |
| Application diagnostic | endpoint alias B | Yes | Direct resolved-config output | Observed |

Do not publish private hosts, absolute home-directory paths, usernames, or machine identifiers in this table.

## Useful discriminating checks

- **Stale process:** compare start time and relevant configuration change; reload only if supported and authorized.
- **Wrong project/profile:** confirm the selected workspace, profile, working directory, and config path using the application's own diagnostics where available.
- **Wrapper override:** inspect the specific wrapper/launcher rather than all shell files.
- **Wrong client:** identify the executable/runtime making the request; shell curl may use different proxy and TLS settings.
- **Redirect or downstream routing:** inspect a sanitized redirect chain or request log. Do not confuse the configured origin with the final destination.
- **Unloaded changes:** determine whether the setting is read at startup, per request, or after an explicit reload.
- **Multiple instances:** tie observations to the relevant process or deployment revision.

## Secret handling

Record whether a secret is present, not its value. Avoid hashes of low-entropy secrets. Redact URL credentials, query strings, headers, exception details, and response bodies as needed. Avoid verbose networking flags that may echo authorization. A report intended for sharing should use synthetic aliases with an explicit private mapping retained locally.

## Source freshness

Consult current official product documentation for resolution rules; record the version. If docs and runtime conflict, preserve both observations and run a scoped discriminating check instead of assuming either is universally correct.
