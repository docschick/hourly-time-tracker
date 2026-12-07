---
title: "Shared symlink marker check"
description: "Check the disposable walkthrough marker without changing files."
type: check
when: "PR changes verification/shared-symlink-walkthrough.md"
---

# Shared symlink marker check

Read `verification/shared-symlink-walkthrough.md` in the PR branch.
The requirement is met only if it contains the exact line `symlink-walkthrough: complete`.
If the file contains `symlink-walkthrough: pending`, report the requirement as unmet and identify that line.
If it contains `symlink-walkthrough: complete`, report the requirement as met.
Do not modify files, run shell commands, add labels, or request reviewers.
