# Optional-component applicability via automatic dating + carry-over flags

Bonus task sets and pre-tests attach to the course, dated by teaching cycle; each exam opts in per component. Which sets apply is computed, not configured: an exam includes the newest set as of its date, plus all older sets when the component's course-level carry-over flag is ON. OFF means a set's results stay valid for every exam until a newer set exists (same-cycle retakes still count them); ON means they stay valid forever. When several sets apply to one student, the best converted result counts — never the sum; for pre-tests, any pass admits.

Chosen over explicit per-exam set selection (rejected: more configuration per exam, though zero magic) for minimal setup effort. Explicit selection remains the escape hatch if the dating heuristic fails.

## Consequences

- An exam's date must fall after its own cycle's task set and before the next cycle's, or it silently picks up the wrong set. Verify against real data as soon as a second cycle exists.
- Results attach to student + task set independently of any registration, and students are global (keyed by Matrikelnummer, created on first sight in any import). Results for unregistered students are retained — dropping them would break carry-over for next-cycle repeaters.
