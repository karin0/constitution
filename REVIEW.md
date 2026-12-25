# Code review checks

- Shared code and callers: when a change alters a shared function, default, contract, or rejection rule, check every caller and sibling endpoint for regressions, concurrency issues, and error-handling assumptions, and confirm tests cover them.
- Sources and live state: verify claims about platform defaults, permissions, producer contracts, existing deployments, and prior design decisions against their authoritative sources, not from consumer code, logs, or fresh-install defaults alone.
- Comparisons and scale: when a change or its rationale compares options or claims impact, check that every option (including the current form) was measured on the same footing and that the affected scale is measured.
- Safety conditions on exemptions: for every allow-rule, lint suppression, exemption, or skipped check, confirm its comment states the sufficient condition that makes it safe rather than a broader rationale that readers could misapply.
- Standalone docs and UI text: in added or edited docs, comments, and UI strings, flag text that only answers a prior review or conversation, or reads like a prompt to an agent instead of standalone facts for its reader.
