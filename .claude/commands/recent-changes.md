---
description: Generate a markdown file documenting recent project changes
argument-hint: [number-of-commits]
---

Generate a markdown file documenting recent changes to this project.

Instructions:
1. Use git log to retrieve the last $ARGUMENTS commits (default: 10 if not specified)
2. Extract commit messages, authors, dates, and changed files
3. Organize changes by type (features, fixes, refactoring, docs, etc.) based on commit messages
4. Create a well-formatted markdown file at ./RECENT_CHANGES.md
5. Include:
   - Summary section with total commits and date range
   - Changes grouped by category
   - For each commit: shortened hash, date, author, and message
   - List of files changed per commit

Format as a clean, readable markdown document suitable for release notes or documentation.
