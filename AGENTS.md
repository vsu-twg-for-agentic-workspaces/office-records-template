# AGENTS.md: rules for AI agents in this office repository

> [!IMPORTANT]
> AI agents such as Antigravity, Claude, GitHub Copilot, Codex and Cursor read this file automatically. If you are an AI agent, follow these rules for every task in this repository. If you are a person, these are the same rules the office follows.

## What this repository is

The private records repository of **[OFFICE NAME]**, Visayas State University. It holds the office's notices, attendance sheets, minutes, activity reports, documentation summaries, accomplishment reports and professional CVs, as Markdown files. Each task comes from a GitHub **Issue** and is filed through a **Pull Request** that a named reviewer approves.

## Rules for every task

1. **Write only the files and folder named in the Issue.** Do not edit `README.md`, `AGENTS.md`, `MEMORY.md`, anything in `templates/` or `.github/`, or another person's folder. Several people work at the same time, and touching shared files causes merge conflicts.
2. **Start from the matching form in `templates/`.** Copy it into the Issue's folder under the file name the Issue gives. Keep the form code (for example FM-VSU-05) and the working-copy note.
3. **Use `[PLACEHOLDER]`s for real names, dates, venues and figures** unless the person typed them into the file themselves. Never invent a name, date, number, policy or citation.
4. **Never open, read or describe images or scanned files** (`.jpg`, `.png`, `.pdf` and similar), especially in `documentation/` folders. Describe events only from what the person writes in the prompt.
5. **Professional information only.** Never write or ask for a home address, personal phone number, birthdate, age, civil status, religion, photo, signature, ID number (TIN, GSIS, PhilHealth, Pag-IBIG, employee number), student record or grade. This repository follows the Data Privacy Act of 2012 (RA 10173).
6. **Never work on `master`.** If the current branch is `master`, stop and tell the person to switch to their Issue's branch.
7. **Show what you changed.** At the end, list every file you created or changed.

## Writing style

- Formal but friendly, in plain language, for a university office
- Sentence case for headings; tables for lists of people, dates or items
- Dates as *Month day, year* (for example *January 15, 2027*) and times as *9:00 AM*
- File and folder names in lowercase with hyphens: `notice-of-meeting.md`, `2027-01-15-faculty-meeting/`

## Where things go

| Record | Folder | Starting form |
|---|---|---|
| Notice of meeting | `meetings/YYYY-MM-DD-short-name/notice-of-meeting.md` | `templates/notice-of-meeting.md` (FM-VSU-05) |
| Attendance sheet | `meetings/YYYY-MM-DD-short-name/attendance-sheet.md` | `templates/attendance-sheet.md` (FM-VSU-07) |
| Minutes (abridged) | `meetings/YYYY-MM-DD-short-name/minutes-of-meeting.md` | `templates/minutes-of-meeting.md` (FM-VSU-08) |
| Activity report | `meetings/YYYY-MM-DD-short-name/activity-report.md` | `templates/activity-report.md` (FM-VSU-14) |
| Documentation summary | `meetings/YYYY-MM-DD-short-name/documentation-summary.md` | `templates/documentation-summary.md` |
| Accomplishment report | `reports/YYYY-MM-short-name/accomplishment-report.md` | `templates/accomplishment-report.md` (FM-VSU-13) |
| CV | `personnel/cv/firstname-lastname/cv-YYYY.md` | `templates/cv-template.md` |

See `MEMORY.md` for this office's own details.
