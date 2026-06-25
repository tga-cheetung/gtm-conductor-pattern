---
description: Dry-run the full conductor pipeline. Renders the account list, enriched contacts, and copy drafts. Zero external write calls. Nothing is sent.
argument-hint: "<campaign brief: ICP + signal + channel>"
---

Run the conductor pattern in preview mode.

1. Invoke the `conductor` agent with the brief in `$ARGUMENTS` and `dry_run: true`.
2. The conductor runs signal-scout, then enricher, then copywriter, validating each handoff.
3. It composes and prints the preview: scored accounts, enriched contacts, rendered drafts, combined tool log, and any anomalies.
4. It stops at STEP 4. No approval gate, no send. This command physically cannot push to a sequencer.

Use this to inspect what a campaign would do before any credit is spent or any message leaves your machine.
