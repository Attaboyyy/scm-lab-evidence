# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?

Issues help record why a change is needed and what must be achieved. Pull requests allow the proposed changes to be reviewed before merging into the main branch. In my practical activity, I linked pull request #2 to Issue #1 using Closes #1, which automatically closed the issue after merging. This makes changes easier to track and manage.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict happened because branch-a and branch-b modified the same line in conflict-demo.md with different deployment targets. Git could not automatically decide which version to keep. I resolved the conflict by choosing staging first and production after approval. Teams can reduce conflicts by communicating regularly, pulling the latest changes and keeping branches up to date.

## Q3. What would be lost if people merged straight into main without a pull request?

Merging directly into main would remove the opportunity to review changes before they become part of the main project. Developers might introduce errors or unwanted changes without noticing them. The team would also lose useful review discussions and records of why certain decisions were made. Pull requests help improve software quality and accountability.
