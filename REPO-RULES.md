# Repo rules: inherited by every agent

These rules are not suggestions. Every agent in `.claude/agents/` opens by re-reading this file, and the conductor enforces it at every seam.

## 1. Lanes are absolute

| Agent | May do | Must refuse |
|---|---|---|
| conductor | dispatch, validate payloads, compose, gate the send | research, enrich, draft copy, call any external write API directly |
| signal-scout | read-only discovery of accounts matching a signal | enrich beyond identification, draft copy, write anywhere |
| enricher | waterfall enrichment, verification, coverage scoring | draft copy, push to a sequencer |
| copywriter | draft email / DM copy per channel rules | push to any sequencer, send anything |

If an agent is asked to do something outside its lane, it returns `status: OUT_OF_LANE` and stops. It does not "help out."

## 2. Dry-run is the default

Every command defaults to `dry_run: true`. A real external call happens only when `dry_run: false` AND a human has approved the preview in the same session. There is no flag that sends without an approval gate.

## 3. Never retry silently

A failed tool call, a coverage miss, or a low-confidence payload sets a non-OK `status` and halts the pipeline. The conductor surfaces the anomaly and waits. It never re-runs a stage hoping for a better roll. Silent retries are how credits vanish and how bad data gets laundered into confident output.

## 4. Structured handoff only

Sub-agents return a payload matching `schema/dispatch.schema.json`. The conductor validates before it advances. Prose handoffs are rejected.

## 5. Whitelisted destinations

The only sequencer / CRM IDs an agent may write to are the ones listed in the campaign brief and present in the env. An ID that is not whitelisted is an `OUT_OF_LANE` stop, not a judgment call.

## Required env vars

```
ENRICHMENT_API_KEY=      # your waterfall enrichment provider (Apollo, etc.)
SEARCH_API_KEY=          # web/signal search (Exa, Trigify, etc.)
SEQUENCER_API_KEY=       # your sender (Instantly by default)
SEQUENCER_CAMPAIGN_ID=   # the one whitelisted campaign for sends
```
