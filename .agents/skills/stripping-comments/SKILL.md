---
name: stripping-comments
description: Strips comments from a diff before review with a fresh Comment Sicko subagent, fixes the refactors its flags call for, and offers to encode claimed constraints as checks. Use for “no-comments”, “strip the comments”, or a comment pass before review.
---

# Strip comments

A Task subagent that didn't write the comments, Comment Sicko, deletes them. You judge its report and fix what it flags. Defer to its fresh perspective: the author defends its own comments.

## Scope

Use the files or diff the user names. Otherwise use the current diff against the base branch, default `main`, including the working tree.

## Steps

1. Snapshot the working tree with `git stash create` (it changes nothing; when it prints nothing, the tree is clean and `HEAD` is the snapshot), so you can revert only Comment Sicko's edits later. Then start a `Task` whose prompt is: “Read <absolute path of this skill>/reference/comment-sicko.md and follow it. Scope: <scope>.” Add nothing else; do not restate its rules.
2. Inspect its report and diff. Reject application-code edits, scope escapes, exception-protected deletions, misstated `MUST KILL` reasons, and flags that treat kept intentional code as guilty. Reshape flags on our-code surprises stay actionable. Do not restore those comments. A keep survives only with proof it is about something we cannot change. Audit missed scoped lint and TypeScript suppressions. Correctness or safety suppressions stay actionable `MUST KILL`s. Restore deletions only with exact exceptions and scoped proof. Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, trace their symbol or load `tracing-decisions` on it. If a kill is ambiguous, do not restore. If a keep is refuted or still ambiguous, delete it. For a rejected report, restore its files from the snapshot with `git checkout <snapshot> -- <files>` and start one fresh Task with the failure named. Reject a second report, report it open, and call this pass failed.
3. Fix trivial accepted flags directly by deleting a dead path, dropping a parameter, or using the real API. If any fix needs a shape, load `sketching-interfaces` once for the accepted set and surrounding code. Stop at the sketch. The sketch shapes; step 4 implements.
4. Implement the smallest root-cause fix in scope. Remove every named workaround. If the root cause is out of scope, land the smallest in-scope fix and report the rest open. `principle-fix-root-causes` and `principle-redesign-from-first-principles` (load `applying-engineering-principles` and read those references) guide intent only. Neither authorizes widening the scope nor fixing instances outside it. Never bolt on symptom guards.
5. Constraint comments say `do not remove`, `do not change wording`, or `talk to X before changing`. Leave keeps about things we cannot change. For the rest, offer the cheapest in-scope type, runtime check, test, or CI lint, and ask the user to approve it in your reply. A Poteto worker thread or other unattended run never asks: it encodes only what its prompt pre-approved. If approved, encode then delete. Otherwise delete, report the constraint open, and sketch the out-of-scope work.
6. Run the project's checks on the result. Report the deletion count, restored comments, reruns, the interface sketch, fixes, encoding offers, encodings, unenforced constraints, and other open work.
