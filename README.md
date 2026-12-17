# Engineering standards

Use this checklist to take a ticket from an agreed outcome to a pull request that another engineer can verify. The running example is a daily sales report for a fictional store.

## Define the behavior

Write down the user, the decision they need to make, and one observable result. For a store manager closing the day, “daily” needs a time zone and a rule for midnight.

> Given two consecutive UTC reports, an order placed at exactly midnight appears once, in the second report.

Confirm the time zone with the project lead. If the business uses local days, test both daylight saving transitions before shipping.

## Review the change

- [ ] Document the start and end of the reporting window. Include the start and exclude the end.
- [ ] Run the example before and after the change. Record the failing case and the corrected totals.
- [ ] Check an empty day, an order exactly on each boundary and two orders with the same timestamp.
- [ ] Compare the sum of two adjacent reports with a single report over the combined period.
- [ ] Remove customer identifiers, credentials and private screenshots from shared examples.
- [ ] Explain how to revert the change and which reports would need to be regenerated.

## Leave a handoff

| Field | Example |
| --- | --- |
| Decision | The sample store closes its books at 00:00 UTC. |
| Evidence | The first day totals 450 cents. The next totals 700 cents. Both reports together match the 1,150-cent ledger. |
| Open question | Should late refunds adjust the original day or the refund day? |
| Next action | The project lead confirms the refund rule before the engineer adds refund cases. |

Try the [reporting exercises](https://github.com/circecareers/sample-engineering-projects) or read how [Circe Careers](https://circecareer.com) organizes engineering pods.
