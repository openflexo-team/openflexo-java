# openflexo-java — Backlog

Features and evolutions to develop in openflexo-java, user requests included (with a **Requested by.** paragraph). Known bugs go to
`KNOWN_DEFECTS.md` (identifiers `JAVA-D-<n>`), not here.

Identifiers are stable and never reused: `JAVA-F-<n>`. Reference them from commits and from other entries.

Status legend: `TODO` · `IN PROGRESS` · `BLOCKED` · `NOT REPRODUCED` · `DONE` · `DEFERRED`.

---

## Resources

### JAVA-F-1 — Save Java compilation units  ·  `DEFERRED`

**GitHub:** [openflexo-team/openflexo-java#1](https://github.com/openflexo-team/openflexo-java/issues/1)

**Problem.** The adapter is read only: `performSave` is a stub, and both resource factories leave `makeEmptyResourceData`
unimplemented. Deferred while the adapter is marked Frozen; until then, a save should refuse explicitly. Comes from T-JAVA-1 of
the former `TA-BACKLOG.md` of openflexo-technology-adapters.
