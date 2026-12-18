# Engineering standards

[Circe Careers](https://circecareer.com) · [Run the example](https://github.com/circecareers/sample-engineering-projects) · [Careers](https://github.com/circecareers/careers)

A reviewer should be able to reproduce a change and explain what remains open. This guide follows a fictional store's daily sales report from ticket to handoff.

## Sprint and handoff templates

- [Sprint acceptance brief](templates/SPRINT_BRIEF.md) — Before coding, agree on scope and a staging test with the client.
- [Daily shift handoff](templates/SHIFT_HANDOFF.md) — At the end of a working block, record test results, blockers and the next owner.

Copy the templates into the client’s private workspace before adding project details.

## Agree on an acceptance test

A store manager wants the total for a single business day. The project lead and engineer first agree on the time zone and what happens at midnight.

> **Given** two consecutive UTC days, **when** a 700-cent sale arrives at midnight, **then** only the second report includes it.

The example uses UTC. If the store closes on local time, add cases for both daylight saving transitions before changing the reporting window.

## Review the pull request

| Check | Evidence to include |
| --- | --- |
| Boundaries | Show the first included instant and the first excluded instant. |
| Completeness | Compare consecutive daily totals to the original ledger. |
| Retry behavior | Replay an order with the same amount, then with a different amount. |
| Privacy | Use synthetic fixtures and remove customer identifiers from logs and screenshots. |
| Recovery | Explain how to revert the change and which reports need a rerun. |

## Reproduce the result

From the [sample repository](https://github.com/circecareers/sample-engineering-projects), run these commands with Python 3.9 or newer.

```sh
python3 -m unittest -v
python3 ledger.py
```

The example splits 1,150 cents into 450 and 700. A repeated import preserves the total. A conflicting amount identifies order B for review.

## Write a handoff

| Field | Example |
| --- | --- |
| Decision | Report in UTC and exclude the next midnight. |
| Verified | The two daily totals match the ledger. An empty day returns zero. |
| Open question | Should refunds adjust the original day or the refund day? |
| Next action | The project lead confirms the refund rule before the engineer adds refund cases. |

[How managed pods work](https://circecareer.com/#managed-pods) · [Organization](https://github.com/circecareers)
