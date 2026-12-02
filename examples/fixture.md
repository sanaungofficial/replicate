# Synthetic example

A customer chooses an available pickup time. On confirmation, that slot disappears from availability. Canceling the pickup releases the slot and records the cancellation.

| Case | Fixture and outcome |
| --- | --- |
| Reserve | Seed two open times. Reserve the first. Confirm the customer sees the selected time and the operator sees one reservation after reload. |
| Conflict | Send two requests for the same open time. Exactly one reservation succeeds. |
| Cancel | Cancel the reservation. The slot becomes available and the operator sees the historical record. |

This example can be used as a small evidence brief. The production packs add ordered screens, dated provenance, and a runnable acceptance suite.
