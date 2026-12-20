---
name: end-to-end-wiring-verification
description: Verify a chain is wired end to end before you call it done
---

# Verify a chain is wired end to end before you call it done

## Trace each function to a live caller

- Search the codebase for every caller of each new function before you mark the function done.

- Treat a function with zero production callers as not done even when its unit tests pass and its constants sit in code.

- Treat scheduler registration as a registration only and check that the scheduler actually invokes the function with real arguments.

- List each orphan function by name with the caller it still lacks and do not hide the list in a passing test count.

- Check that a scoring function reads the fields the collection step writes and flag any field that is collected and never read.

## Run real data through the whole chain

- Run one real end to end pass with real inputs before you call any ring of the chain done.

- Treat a hand fed fixture, a manual script run, and a desktop research pass as a dry run only and never as proof that the production chain runs.

- Record rows in and rows out, errors, and cost for the pass and name the stage where rows stop moving.

- Treat a run that finishes in milliseconds with zero rows as an empty run and never read it as proof that intake works.

- Check that each stage writes its output where the next stage reads it, including account identity, database setup, and target lists, before you blame the data.

## Judge the work by its output, not by its existence

- Call a report done only when a reader can use it and read the full output yourself before you hand it over.

- Put the entry point first with where to cut in, what advantage applies, how to act, and for whom, and move scores, source tiers, and checklists to an appendix.

- Treat an empty abstract, an outline expanded into paragraphs, and a chapter list with no analysis as unfinished even when every chapter exists.

- Mark a draft completed only when its analysis is substantive and say plainly which scores are missing and why when data is absent.

## Stop and fix the broken ring before you polish the next one

- List every gap with its evidence and its ring before you decide the order of fixes.

- Treat a gap that was recorded before deploy as non blocking as still open until a real run closes it.

- Stop polishing a later stage while an earlier ring is not through and fix the earlier ring first.

- Stop the deploy when the end to end run fails and leave production code, database, and configuration untouched until the run passes.

## Alternatives for better results

- Add a call graph check to the deploy checklist so an orphan cannot reach production unnoticed.

- Keep one wiring record per function with its callers and its last real run so a later audit can see what actually ran.

- Re-run the full chain after any rebase or config change instead of trusting that a passing unit suite still proves the wiring.
