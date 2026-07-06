# Points are immutable mirrors of imported files

Point values (exam, bonus, pre-test) are never edited in the system. A wrong number is fixed by correcting the source file (OPAL export, QIS list) and re-importing with a diff preview; individual decisions are expressed as documented per-student overrides of grade or status, never as point edits. This keeps provenance unambiguous — every number traces to a file — at the cost of a re-import round-trip for small fixes.
