# PRD: points-manager — exam management with QIS round-trip, OPAL imports, bonus & pre-test components

> Snapshot of [issue #1](https://github.com/bladewing/points-manager/issues/1) (2026-07-07). Per `docs/agents/issue-tracker.md` the GitHub issue is the living document; update there first.

## Problem Statement

Lecturers at the chair grade university exams by juggling Excel files: student registrations exported from QIS, points exported from OPAL (Saxony's course management system), hand-maintained bonus point lists from semester exercises, and admission lists from pre-exam tests. Combining these by hand is error-prone (mismatched Matrikelnummern, forgotten no-shows, mis-applied bonus rules), opaque when a student appeals, and has to be redone from scratch for every retake — including working out which old bonus/admission results still count under the course's carry-over rules.

## Solution

points-manager is a shared web app for the chair that owns the full exam workflow: import QIS registrations, import points from OPAL, apply configurable bonus-task and pre-exam-test rules (including carry-over across attempts), compute grades via explicit step-table keys, force a per-student review before anything leaves the system, and export results in exactly the QIS registration file format for upload. Every rule (conversion keys, pass gates, carry-over) is explicit configuration, so any grade can be explained and defended after the fact.

## User Stories

### Accounts & access
1. As an admin, I want to create local username/password accounts for chair staff, so that only authorized colleagues can access grade data.
2. As a staff member, I want to log in and have full access with a single role, so that the team can share all courses without permission bureaucracy.

### Courses & exams
3. As a lecturer, I want to create a course representing an abstract module (e.g. "Programmieren 1"), so that all exams and optional-component results of that module accumulate in one place over the years.
4. As a lecturer, I want to add dated exams to a course (Haupttermin, Nachtermin, next year's sitting), so that the course holds a flat chronological list of sittings.
5. As a lecturer, I want to configure per exam whether it uses the course's bonus component and/or pre-exam test component, so that optional components only apply where the exam regulations say so.

### Students & registrations
6. As a staff member, I want students to be global records keyed by Matrikelnummer, created on first sight in any import, so that registrations and results link up across exams, courses, and teaching cycles.
7. As a staff member, I want to import the QIS registration Excel for an exam, so that the registered students enter the system without manual typing.
8. As a staff member, I want re-importing an updated registration file to show a diff preview (added / removed / status-changed) that I confirm before it applies, so that a wrong file can't silently corrupt the registration list.
9. As a staff member, I want students who vanished from the registration file to be soft-deregistered rather than deleted, so that the audit trail and their imported results survive.
10. As a staff member, I want withdrawals (Rücktritt/Attest) to be read from the registration import, so that withdrawn students automatically get the correct status instead of counting as no-shows.

### Points import (OPAL)
11. As a staff member, I want to import exam points from an OPAL export file, so that grading uses the authoritative points without retyping.
12. As a staff member, I want OPAL rows matched to students by Matrikelnummer (with username and e-mail shown as corroborating hints), so that points land on the right student.
13. As a staff member, I want unmatched OPAL rows listed for manual resolution instead of being guessed by name or silently dropped, so that no result is lost or misassigned.
14. As a staff member, I want exactly one total points value stored per student per exam, so that the data model mirrors what QIS needs and what the grading key consumes.
15. As a staff member, I want to re-import a corrected points file (same diff-preview pattern) when a mistake is found, so that in-system points always mirror the source file and are never hand-edited.

### Bonus tasks
16. As a lecturer, I want to define dated bonus task sets on a course, each containing one or more bonus tasks, so that each teaching cycle's exercises are captured without colliding with earlier years.
17. As a lecturer, I want to choose per task set whether one key converts the summed raw points of all tasks, or each task has its own key and the resulting bonus points are summed, so that different exercise schemes are supported.
18. As a lecturer, I want conversion keys to be explicit step tables (min raw points → bonus points) with validation that thresholds descend, so that every conversion is auditable when a student complains.
19. As a staff member, I want to import bonus raw points per task from OPAL exports, so that exercise results flow in through the same matching pipeline as exam points.
20. As a staff member, I want bonus results stored even for students not registered to any exam of the course, so that late registrants and next-cycle repeaters keep their earned bonus.
21. As a lecturer, I want bonus points added to exam points before the grading key is applied, so that bonus improves the grade continuously rather than in ad-hoc steps.
22. As a lecturer, I want a per-course pass-gate flag (default on) so that bonus only counts for students whose raw exam points already pass, keeping the system compliant with "Bonuspunkte können nicht zum Bestehen führen" regulations — while courses under different regulations can turn the gate off.

### Pre-exam test (admission)
23. As a lecturer, I want to define a dated pre-exam test on a course with a pass/no-pass key, so that only students who passed it have the right to sit the exam.
24. As a staff member, I want to import pre-test results either as raw points with a configurable pass threshold or as a direct pass/fail column, so that any source system's export can be consumed.
25. As a staff member, I want to view and export the admission list for an upcoming exam, so that admission can be checked at the door.
26. As a staff member, I want exam points imported for a non-admitted student to be stored but prominently flagged and excluded from grading, so that admission is enforced without import failures blocking real-world exceptions.
27. As a staff member, I want to override admission per student with a mandatory documented reason, so that appeals and clerical errors can be resolved inside the system.

### Carry-over
28. As a lecturer, I want two carry-over flags per course — one for the bonus component, one for the pre-test component — so that the course's exam regulations are configured once and apply uniformly to all its exams.
29. As a staff member, I want each exam to automatically include the course's newest task set/pre-test as of the exam date, plus all older ones when that component's carry-over flag is ON, so that the right results apply without manual linking.
30. As a lecturer, I want carry-over OFF to mean "results stay valid until a newer set exists", so that the same cycle's retake (Nachtermin) still honors the semester's bonus and admission.
31. As a lecturer, I want carry-over ON to mean results stay valid for all future exams of the course, so that repeaters keep what they earned.
32. As a staff member, I want a student with results from multiple included task sets to get the best single set (each converted via its own key, maximum taken; admitted if any included pre-test was passed), so that carried-over results never sum beyond a single cycle's maximum.

### Grading
33. As a lecturer, I want a per-exam grading key as a step table (min points → grade) over the 11-step German scale (1.0 … 4.0, 5.0), so that the points-to-grade mapping is explicit and defensible.
34. As a lecturer, I want a generator that prefills the grading key from max points and a pass percentage with linear steps, so that I don't type eleven rows for every exam.
35. As a lecturer, I want editing the grading key to recompute all grades of that exam, so that boundary shifts after a Notenkonferenz apply fairly to everyone at once.
36. As a lecturer, I want per-student grade/status overrides with a mandatory reason (e.g. Täuschung → 5.0) that survive recomputation and are visibly marked, so that individual decisions are possible and auditable.

### Review & export
37. As a staff member, I want a review view per exam where every registration has a proposed status — graded (points exist), no-show (no points), withdrawn (from import), not admitted (from pre-test) — so that gaps are resolved deliberately, not silently.
38. As a staff member, I want the QIS export blocked until every registration's status is confirmed, so that no forgotten import turns a cohort into no-shows on their transcripts.
39. As a staff member, I want the export produced in exactly the format of the imported QIS registration file with grades and status codes filled in, so that the university system accepts the upload without manual rework.

### Statistics & audit
40. As a lecturer, I want a per-exam statistics panel (grade distribution, pass rate, average, no-show count, bonus impact), so that Klausureinsicht and committee questions are answerable at a glance.
41. As an admin, I want an audit log of imports, exports, grading-key changes, and overrides (who, what, when), so that every published grade can be traced to its inputs and decisions.
42. As an admin, I want a per-course archive/delete action, so that data can be removed manually when the retention period expires.
43. As a staff member, I want the UI in German (via i18n with German as the only initial locale), so that domain terms like Matrikelnummer, Nachtermin, and Notenschlüssel appear verbatim.

## Implementation Decisions

- **Stack**: Django + PostgreSQL, server-rendered templates (HTMX where dynamic behavior is needed). No separate frontend framework. Django's built-in auth with local accounts and a single role; architecture must keep LDAP (django-auth-ldap) as a drop-in for later. German UI through Django i18n.
- **Deployment**: Docker Compose stack (app, Postgres, reverse proxy with HTTPS) on a university-network VM; nightly pg_dump backups. Not part of the application code proper, but the repo ships the compose file.
- **Domain model**:
  - `Course` = abstract module; holds a flat chronological list of `Exam`s (no term/semester entity).
  - `Student` = global, keyed by Matrikelnummer; also stores username/e-mail as seen in OPAL exports.
  - `Registration` = student × exam, with status (registered / deregistered / withdrawn) sourced from QIS imports; soft-deleted, never hard-deleted.
  - Bonus task sets and pre-tests attach to the course, dated by teaching cycle. Each contains its conversion key(s) as step tables. Exams carry two opt-in flags (use bonus / use pre-test).
  - Results (exam points, bonus raw points per task, pre-test result) attach to the student, independent of registration.
  - Per-student overrides (grade/status/admission) are separate records with mandatory reason, surviving recomputation.
- **Set inclusion rule** (carry-over): an exam includes the newest task set/pre-test of the course as of the exam date; if the component's course-level carry-over flag is ON, it additionally includes all older sets. When multiple sets apply to a student, the best single set wins (per-set conversion, then max; pre-test: pass if any passed). Never summed across sets.
- **Grading pipeline** (pure function over inputs): raw exam points → admission check (flag + override) → bonus (best applicable set, pass-gate flag per course, default on) → grading key step table → grade; per-student override trumps last. Recomputation is always total and derived — no computed value is ever stored as hand-edited.
- **Keys**: all keys are explicit descending step tables. The exam grading key covers the 11-step German scale and has a generate-from-template helper (max points + pass %). The 4.0 row defines the pass threshold used by the bonus pass-gate.
- **Imports**: three importers (QIS registrations, OPAL points, pre-test results) share a common pipeline: parse Excel → match by Matrikelnummer → diff preview → confirm → apply; unmatched rows surfaced for manual resolution. Points are corrected only by fixing the source file and re-importing.
- **Export**: QIS export is a round-trip of the registration file format with grade/status columns filled. Gated by the review step: every registration must have a confirmed status first.
- **Format contracts**: exact column layouts, withdrawal encoding, and QIS status codes (no-show, not admitted, …) are pinned by real fixture files the user provides (anonymized QIS exports, OPAL exports) — the import/export layer is built against these fixtures, not guessed layouts.
- **Audit log**: append-only records for imports (file, counts), exports, key changes, and overrides.
- **Delivery increments**: (1) core round-trip — course/exam setup, QIS import, OPAL points import, grading key, review gate, QIS export; (2) bonus tasks + pre-test/admission; (3) carry-over.

## Testing Decisions

Tests exercise external behavior at three seams, top-down where possible (greenfield repo — no prior art; these tests establish the house style):

- **File round-trip seam (highest)**: golden-file tests drive the importers with the real fixture files and assert the produced QIS export cell-by-cell against an expected file. This is the system's outermost contract and the primary regression net. Blocked until the user supplies fixtures; the fixtures become repo test assets.
- **Grading engine seam**: the entire rule chain (admission → bonus set selection & conversion → pass gate → grading key → override) is a pure function from explicit inputs to grade/status. Table-driven unit tests cover the decision matrix: carry-over on/off × multiple sets × pass-gate on/off × override present × non-admitted × withdrawn × no-show. No database, no mocks.
- **Workflow seam**: Django test client tests for the stateful flows — re-import diff preview and confirmation, soft-deregistration, review-gate blocking the export until all statuses are confirmed, override with mandatory reason. Assert on responses and resulting database state, never on internals.

Good tests here assert observable outcomes (export file contents, computed grades, blocked/unblocked export) and never implementation details (model internals, private helpers). Import parsers are additionally fuzzed lightly with malformed fixtures (missing columns, duplicate Matrikelnummern) asserting rejection with useful errors.

## Out of Scope

- LDAP/SSO login (architecture stays ready; not built now).
- Role distinctions beyond a single staff role.
- Per-exam carry-over overrides (course-level flags only).
- Per-task exam point breakdowns and task statistics (totals only; detail stays in OPAL).
- Editing points inside the system (corrections happen via re-import).
- Cross-semester reporting, trends, printable/PDF reports.
- Automatic retention expiry and GDPR self-service tooling (manual archive/delete + audit log only).
- A term/semester entity (flat course → exams model is deliberate).

## Further Notes

- **Fixtures are the critical path**: nothing in the import/export layer should be built before the QIS and OPAL sample files exist in the repo.
- **Known risk (accepted)**: the auto-dating set-inclusion rule is the "most magic" of the considered options. It assumes every exam date falls after its own cycle's task set and before the next cycle's. First thing to verify with real data in increment 3 — a Nachtermin dated after the next semester's tasks were created would silently pick up the wrong set. If that ever bites, the escape hatch is per-exam explicit set selection, which the model should not preclude.
- Decisions here were resolved in a full grilling session (deployment, model, carry-over semantics, key shapes, enforcement, export gating); this PRD is their canonical write-up. Consider capturing the vocabulary (course, task set, carry-over, review gate) in `CONTEXT.md` per this repo's domain-docs convention.
