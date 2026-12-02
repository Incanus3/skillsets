---
name: branch-change-stats
description: Use when asked for branch change stats, a diffstat, or file and line counts grouped into code, tests, docs, and other.
---

# Branch Change Stats

1. Identify the current branch and its intended target using the repository's version-control conventions. Honor an explicit target. Otherwise use the branch's stack parent or configured target when known, then fall back to the default branch. For a branch summary, compare the merge base with the committed branch tip and report whether the working tree is clean. Include working-tree edits only when requested.
2. Read per-file additions and deletions from the cumulative diff. For Git, use `git diff --find-renames --numstat -z <target>...<branch>` where permitted. Count each rename once, using its destination path. Count binary files as files and omit them from line totals.
3. Assign each file to one group in this order:
   - **Other** — agent skill files, including entries and their bundled references, examples, and assets.
   - **Docs** — documentation and its supporting files, including Markdown and files under `docs/`.
   - **Tests** — test sources, fixtures, and test resources.
   - **Other** — production resources, database migrations, build files, lockfiles, and CI configuration.
   - **Code** — production source files.
   - Assign any remaining files to **Other**.
4. Report the branch, target, merge-base commit, and commit count. Show a compact Markdown table with Code, Tests, Docs, Other, and Total rows and Files, Added, Removed, and Net columns. Compute net as added minus removed. Check the totals against the overall diffstat and briefly note any classification choices that affect interpretation.
