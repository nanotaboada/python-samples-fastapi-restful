---
name: create-adr
description: Write a new Architecture Decision Record in docs/adr/ using the project template and numbering, or supersede an existing one. Use when a change introduces or reverses an architectural, technology, API contract, or workflow decision.
---

# Create an ADR

1. Apply the three-part test in `CONTRIBUTING.md` (real alternatives, reasoning
   not inferable from the code, costly to reverse); skip the ADR if it fails.
2. Check the Index in `docs/adr/README.md` for the next number.
3. Copy `docs/adr/template.md` to `docs/adr/NNNN-short-title.md` (zero-padded
   four-digit number) and fill in every section.
4. Set Status to `Proposed` until agreed, then `Accepted`.
5. ADRs are append-only: never edit an accepted ADR's decision. To replace
   one, set the old ADR's Status to `Superseded by ADR-NNNN` and
   update its row in the Index.
6. Add the new row to the Index table in `docs/adr/README.md` and update the
   ADR range in `CLAUDE.md` ("ADR-0001–NNNN").
7. Reference the ADR from the issue and the CHANGELOG entry.
