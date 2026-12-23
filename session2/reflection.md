# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?
An Issue records why a change is needed and what counts as done, through its context and acceptance criteria. The pull request then carries the actual change, the review discussion and the merge. Because my pull request #2 said "Closes #1", GitHub linked the two and closed the issue when the pull request was merged. This means anyone can follow the change from its reason to its result.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
Branch-a and branch-b both started from the same commit and changed the same line of conflict-demo.md in different ways. Git merged branch-a without trouble, but when I merged branch-b it could not tell whether "staging" or "production" was correct, so it stopped and asked me to decide. A team can reduce this by pulling often, keeping branches short, and agreeing who changes which file or section.

## Q3. What would be lost if people merged straight into main without a pull request?
There would be no review before the change reaches main, so a mistake could break the working version without anyone noticing. There would also be no record of why the change was made, who checked it and how it was discussed. In my own repository, the pull request is what links the commit to issue #1 and keeps my review comments.
