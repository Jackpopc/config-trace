# Synthetic example: stale launcher environment

## Inputs
- Project config sets the endpoint to https://new.example.invalid.
- A wrapper sets the same product-specific key to https://old.example.invalid.
- The supplied synthetic product documentation says this environment key overrides the file.
- A supplied effective-config diagnostic from the relevant process resolves the old endpoint.

## Diagnosis
The wrapper override is supported by both the documented rule and runtime observation. The file edit was valid but did not change the effective value.

## Correction and verification
Remove the obsolete override from the owning wrapper when within scope, relaunch the affected application if required, then rerun its sanitized effective-config diagnostic and the original connection check.

## Boundary
The precedence rule is part of this fictional fixture. Do not reuse it for a real product without checking that product's rules. No network requests to these reserved example domains are needed.
