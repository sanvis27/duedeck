# DueDeck

I built DueDeck so I could see what’s due this week without checking four different tabs. It brings deadlines from NC State Moodle, WebAssign, Gradescope, and Gmail into one Chrome popup.

[Privacy policy](https://sanvis27.github.io/duedeck/) · [How imports work](#how-imports-work) · [What happens when a deadline changes?](#what-happens-when-a-deadline-changes)

![DueDeck showing two pending assignments in a sample semester, one due today and one tomorrow](dashboard.png)

*The screenshot uses fictional coursework. This repository contains the public documentation for DueDeck 0.6.0.*

## How imports work

Select a semester, open the page you want to import from, and click the matching button in DueDeck. You can also add an assignment by hand.

| Source | What to open | What to check |
| --- | --- | --- |
| NC State Moodle | Dashboard → Timeline | Load more activities first if a deadline is missing from the list. |
| WebAssign | Current Assignments or My Assignments | Select the course you want to import. Repeat for each course. |
| Gradescope | A course’s student assignment table | DueDeck uses the regular deadline, even when late submissions are allowed. |
| Gmail | A conversation with one matching message expanded | Set the allowed sender and default course, verify the sender, then review the deadlines before saving. |

Imports run when you request them. **Refresh All** reloads the records saved in Chrome. To check for new deadlines, run another import from the course page.

## What happens when a deadline changes?

Suppose Gradescope moves Problem Set 4 from Tuesday to Thursday. Import the course again and DueDeck updates the matching assignment. Your notes and completion status stay intact. If you already set your own deadline for that assignment, DueDeck keeps your edit.

Matching depends on the source and semester. Two classes can both have a “Homework 1,” so a shared title alone is never enough to merge assignments across courses. If DueDeck cannot tell which record to update, it skips the match. Check skipped items against the original page.

## How it works in Chrome

DueDeck uses JavaScript, HTML, CSS, and Chrome’s Manifest V3 extension APIs. The toolbar action grants temporary access to the active tab. When you request an import, a reader for that platform extracts assignment details from the page. Gmail imports use a preview so you can choose what to save.

Assignments and settings stay in the current Chrome profile in `chrome.storage.local`. DueDeck has no background inbox scanner or external database. Uninstalling the extension removes its local records.
