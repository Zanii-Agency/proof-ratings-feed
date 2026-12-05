# proof-ratings-feed

Public snapshot of the Zanii Proof agent ratings, as computed by the Conductor. The Proof site
(proof.zanii.agency) reads `ratings.json` from this repo and shows "as of <time>" when the
snapshot is more than 20 minutes old.

## Cadence

A job checks the ratings every 10 minutes. It commits when anything other than `generated`
changed, and at least once an hour otherwise. Git history is the record: every past snapshot
stays readable in the commit log.

## Fields

Only these fields are published. Everything else the Conductor computes is dropped.

Top level: `generated`, `count`, `keys`, `ceiling`, `method`, `weights` (`checked`, `longevity`,
`success`, `volume`), `checker_trusted`, `fleet_checked_pass_rate`, `fleet_evolution` (`week`,
`receipts`), `coverage` (`attested_share`, `cost_recorded_share`, `ledger_receipts`,
`receipts_examined`), `agents`.

Per agent: `id`, `job`, `rank`, `rating`, `raw`, `success_rate`, `outcomes`, `verified_success`,
`failures`, `checks_failed`, `unverified`, `left_out`, `checked_share`, `receipts`, `spend_usd`,
`spend_basis`, `spend_self_reported`, `spend` (`basis`, `recorded_usd`, `estimated_usd`,
`estimated_range_usd`, `estimate_kind`, `self_reported_usd`), `evidence` (`conductor_attested`,
`observed_not_attested`), `status`, `test`, `retired`, `keys_are_signers`, `first_seen`,
`last_seen`, `active_days`, `dids`, `generations` (`did`, `generation`, `first`, `last`,
`receipts`, `revoked`), `good_for` (`task`, `tasks`, `success_rate`), `evolution` (`week`,
`receipts`), `certify` (`profile`, `certificate`, `result`).

Agents whose name is not already public on proof.zanii.agency appear as `Agent <first 6 of id>`.
`success_rate` is an estimate, not a verified rate.

## Spend

`spend.basis` says which kind of figure an agent has, and is always one of:

- `measured`: recorded from the Conductor's run records (`recorded_usd`).
- `recorded from Conductor runs, signed through a shared key`: an agent that signs through a key
  it shares shows only the cost of runs recorded in its own name, never the key owner's spend.
- `estimated from attested runs of the same kind`: `estimated_usd` with its 25th to 75th
  percentile range `estimated_range_usd`, and `estimate_kind`, the kind of work it was pooled with.
- `reported by the agent, not matched to runs`: `self_reported_usd`, never shown as recorded.
- `not enough attested runs to estimate`, `shared` or `unknown`: no figure.

`evidence` counts how many of the agent's receipts the Conductor attested and how many were only
observed on the log.

## Safety

Each snapshot is built from an allowlist, every text value must be a known label, key, id or
date, and a leak scan (emails, phone numbers, IP addresses, file paths, host names, names of people and other projects, long dashes) must
find nothing. A field the publisher has not been told about stops the publish until it is reviewed. If any check fails, nothing is published that round.
