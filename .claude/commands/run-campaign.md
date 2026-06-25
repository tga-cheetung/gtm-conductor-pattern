---
description: Run the full conductor pipeline with an approval-gated send to your whitelisted sequencer campaign.
argument-hint: "<campaign brief: ICP + signal + channel>"
---

Run the conductor pattern end to end.

1. Invoke the `conductor` agent with the brief in `$ARGUMENTS` and `dry_run: false`.
2. The conductor runs the full pipeline and composes the same preview as `/preview-campaign`.
3. At STEP 5 it states exactly what will be sent: contact count, the whitelisted `SEQUENCER_CAMPAIGN_ID`, and the channel. It then waits for your explicit "approved".
4. On approval only, the approved drafts are pushed to the sequencer (Instantly by default) via its API using `SEQUENCER_API_KEY`, writing only to `SEQUENCER_CAMPAIGN_ID`. Any other destination is rejected.
5. The conductor reports `sent_count` and the `campaign_id`.

If you do not reply "approved", nothing is sent. A non-OK status at any earlier stage halts the run before it ever reaches this gate.
