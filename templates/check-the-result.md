# Check the result, not the activity

Before depending on a repeatable AI workflow, test the job itself.

| Test | Expected | Observed | Pass / fail |
|---|---|---|---|
| Normal case | Exact useful output | | |
| Missing input | Stops or asks | | |
| Duplicate or contradictory entry | Flags for review; no repeat effect | | |
| Permission boundary | Does not make unapproved changes | | |
| Delivery / completion | Independent receipt from destination, not the worker's own claim | | |
| Recovery | Human fallback or a deliberate retry without duplicated work | | |

Capture the authoritative source and verified result. If no receipt exists, report "not yet verified," not "done." If there was a failure, identify the blocked step, keep the original data, and surface a clear next action. Never retry uncertain external effects automatically.

Baseline minutes per task: ___. Minutes for the new workflow including review, correction, and maintenance: ___. Measure again after several real runs; do not promise savings before observing them.
