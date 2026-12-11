# Reviews, fixes and rechecks

Part of atelier-symphony; its SKILL.md rules govern.

## Review by report
This applies to any artifact (a diff, a score, a document), not only code.
1. **Read only what you need.** No role reads an artifact it doesn't need for its own step.
2. **The reviewer reads and reports.** An independent reviewer run reads the artifact and writes the `review` row: the verdict, the checks it ran, the evidence pointers (row ids, shas, paths) and any reused evidence. The conductor records the report unchanged.
3. **No outside reviewer.** All review happens inside the owning agent's own runs. A human merges.
4. **Self-review is not independent review.** An author re-reading its own diff is useful, but never counts as the independent review. Neither does the conductor's acceptance.
5. **Workers and conductor read pointers.** Workers read only their own part, its listed files and the progress row. The conductor reads pointer reports, not the workers' artifacts.

This method is used in the score check, the boundary reviews and the final combined review. For a PR, also follow [`pr-self-review`](https://github.com/chouswei/skills-design/tree/main/pr-self-review).

## Fixes, rechecks and replans
1. **Ordinary fixes stay local.** A code, test or metadata fix to a must-fix item, a red check, a merge conflict or a gate failure is made by the owning part's run, and the affected checks are rerun. It creates no new movement.
2. **No automatic replans.** Gate failures, merge conflicts, test mistakes and model revision changes are not automatically replans. The conductor decides whether the claim, a contract or a dependency is invalidated. If not, the fix is local.
3. **Replan only on invalidation.** A wrong test goes to a fresh prober. An invalidated score or contract goes to the orchestrator for a re-cut: a new `plan` row with a `replaces` link. A re-cut counts toward the movement cap.
4. **Recheck scope.** After a fix, the recheck covers the original finding, the delta, and the affected dependencies. A fresh reviewer run rechecks a reviewer finding; the conductor rechecks its own acceptance findings.
5. **Reuse passing evidence.** Passing evidence is keyed to its check's own inputs. Where those are unchanged, cite it by row id and sha and reuse it, even if the branch head moved. Do not re-review unchanged artifacts wholesale.
6. **The final review validates reuse.** The final combined review confirms each piece of reused evidence still applies to the combined artifact.
7. **An author's self-review of a fix does not stand in for the independent recheck.**
