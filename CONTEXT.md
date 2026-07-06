# points-manager

Exam management for a university chair: exam registrations come in from QIS, points come in from OPAL, the system computes grades — including optional bonus and admission components — and exports results back to QIS.

## Language

### Structure

**Course**:
A module as it exists in the curriculum (e.g. "Programmieren 1"), taught repeatedly over the years; it owns all of its exams and optional components.
_Avoid_: module, lecture, course offering

**Exam**:
One dated examination of a course that students register for and receive a grade from.
_Avoid_: sitting, test, attempt

**Teaching Cycle**:
One run of a course's teaching. Cycles are implicit: a cycle ends when a newer task set exists for the course.
_Avoid_: semester, term

**Student**:
A person identified by Matrikelnummer, existing independently of any registration or course.

**Matrikelnummer**:
The university-wide student identifier and the only join key between QIS and OPAL data.
_Avoid_: student ID, username

**Registration**:
The QIS-recorded fact that a student will sit a specific exam. A registration is registered, deregistered, or withdrawn.
_Avoid_: enrollment

### Optional components

**Bonus Task Set**:
A dated collection of bonus tasks from one teaching cycle whose raw points convert into bonus points via a conversion key.

**Bonus Task**:
A single graded exercise inside a bonus task set.
_Avoid_: exercise sheet, assignment

**Bonus Points**:
Points added to exam points before grading.

**Pass Gate**:
The per-course rule that bonus points may improve a grade but never turn a fail into a pass.

**Pre-Test**:
A dated pass/no-pass assessment of one teaching cycle; passing it earns admission to the course's exams.
_Avoid_: pre-exam test, mock exam, Probeklausur

**Admission**:
A student's right to sit an exam — earned by passing an applicable pre-test, or granted by override.
_Avoid_: eligibility

**Carry-over**:
A per-component course policy. OFF: results count for every exam until a newer set exists (the whole cycle, retakes included). ON: results count forever.

**Best Set Wins**:
When several task sets apply to one student, the highest converted result counts — never the sum. For pre-tests: passing any applicable one admits.

### Grading

**Conversion Key**:
A descending step table mapping a task set's raw points to bonus points.

**Grading Key**:
A per-exam step table mapping final points to a grade on the 11-step German scale; its 4.0 row is the pass threshold.

**Exam Points**:
The points a student scored in the exam itself — a single total per student, imported from OPAL.

**Final Points**:
Exam points plus applicable bonus points; the input to the grading key.

### Workflow

**No-show**:
A registered student with no exam points; the default status proposed at export.
_Avoid_: absent

**Withdrawal**:
A registration ended for an accepted reason (e.g. medical certificate), as recorded by QIS and arriving via the registration import.
_Avoid_: cancellation

**Deregistered**:
A registration that disappeared from a newer QIS import; kept for the record, excluded from grading and export.

**Override**:
A documented per-student manual decision (grade, status, or admission) with a mandatory reason; it survives recomputation.

**Review Gate**:
The mandatory confirmation step before a QIS export in which every registration's status must be resolved.

### External systems

**QIS**:
The university's exam administration system — source of registrations and withdrawals, target of the grade export. Its file format defines the round-trip.

**OPAL**:
The Saxon learning management system — source of all points: exam, bonus task, and pre-test.
