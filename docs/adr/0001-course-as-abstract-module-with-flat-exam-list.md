# Course = abstract module with a flat, dated exam list

A Course is the module itself ("Programmieren 1") and owns a flat chronological list of exams — there is no term/semester-offering entity. Teaching cycles exist only implicitly, through the dates of task sets and exams. Chosen over a Course → Term → Sitting hierarchy to keep the model at two levels; the cost is that cycle membership must be derived from dates (see ADR-0002).
