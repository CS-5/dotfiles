---
name: deslop
description: Remove AI code slop from the current branch's diff against its base branch
---

# Remove AI code slop

Check the diff against the base branch, and remove all AI generated slop introduced in this branch.

The base is the branch the work merges into: the open PR's base, else the one the project's instructions name, else the remote's default branch. Diff from the merge base (`git diff origin/<base>...HEAD`) and include uncommitted changes.

This includes:

- Extra comments that a human wouldn't add or is inconsistent with the rest of the file
- Extra defensive checks or try/catch blocks that are abnormal for that area of the codebase (especially if called by trusted / validated codepaths)
- Casts to any to get around type issues
- Any other style that is inconsistent with the file

Report at the end with only a 1-3 sentence summary of what you changed
