# [OFFICE NAME] records

The private records repository of **[OFFICE NAME]**, Visayas State University: our notices, attendance sheets, minutes, activity reports, documentation, reports and CVs, with every change recorded.

> [!NOTE]
> **This repository started from a template.** Facilitators of the *Capacity Building in Using AI Agents and Workflows in the University* workshop provide [`office-records-template`](https://github.com/vsu-twg-for-agentic-workspaces/office-records-template). The office's focal person creates the office's own private copy with **Use this template**, following the [focal-person setup guide](https://github.com/vsu-twg-for-agentic-workspaces/workshop-participant-materials/blob/main/modules/module-4-project-management/office-org-setup-guide.md). After that, the copy belongs to the office: replace every `[OFFICE NAME]` and fill in [`MEMORY.md`](MEMORY.md).

> [!IMPORTANT]
> **Private does not mean secret.** Every member of the office can open every file here, and Git keeps every version of a file even after it is deleted. AI assistants also send the files they read to their providers. So this repository holds **office records and professional information only**: no home addresses, personal phone numbers, birthdates, civil status, ID numbers, signatures, student records, grades or other sensitive personal information (Data Privacy Act of 2012, RA 10173). Photos go in only with the consent of the people in them.

## How this office uses Issues

An **Issue** is a request slip: one task, for one person, with a named reviewer.

1. **The clerk writes the Issue** with the [**Office task** form](../../issues/new/choose). It names the **assignee**, the **reviewer**, the files and folder, the due date and the done criteria. The clerk adds it to the `Office tasks` board in **Todo**.
2. **The assignee does the work on a branch.** They make a branch from the Issue, post "Starting now" on the Issue, and move the card to **In Progress**. They draft with an AI assistant using a C-R-I-S-P prompt, check the draft with the 5-point review, then type in the real details.
3. **The assignee opens a Pull Request** with `Closes #` and the Issue number, and chooses the reviewer named in the Issue.
4. **The reviewer checks the Pull Request** against the Issue's done criteria, asks for fixes with **Request changes** if something is missing, then approves and merges. The Issue closes and its card moves to **Done**.

**House rules:** write only the files your Issue names; never edit this `README.md`, `AGENTS.md`, `MEMORY.md`, `templates/` or another person's folder in a task; never commit straight to `master`.

Quick links: [Issues](../../issues) · [New office task](../../issues/new/choose) · [Pull requests](../../pulls) · [Projects (board)](../../projects) · [Labels](../../labels)

## What is in this repository

| Folder or file | What it holds |
|---|---|
| [`meetings/`](meetings/README.md) | One folder per meeting or activity (`YYYY-MM-DD-short-name/`): notice, attendance, minutes, activity report, documentation |
| [`personnel/cv/`](personnel/cv/README.md) | One folder per person (`firstname-lastname/`) with a professional CV per year |
| [`reports/`](reports/README.md) | One folder per report (`YYYY-MM-short-name/`), such as accomplishment reports |
| [`templates/`](templates/) | The starting forms below; copy, never edit, during a task |
| [`assets/`](assets/README.md) | Shared images such as the unit logo |
| [`AGENTS.md`](AGENTS.md) | Rules that AI agents read automatically: where files go and the data rules |
| [`MEMORY.md`](MEMORY.md) | This office's details, roles and labels |
| [`.github/ISSUE_TEMPLATE/office-task.yml`](.github/ISSUE_TEMPLATE/office-task.yml) | The **Office task** Issue form |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | The Pull Request checklist: `Closes #`, what I did, what I checked |

## Starting forms

The VSU forms below are **working copies for workshop practice**, adapted from the official forms with their form codes kept. They are not the controlled official forms: for a copy you sign and send, use the current form from your unit's document control.

| Form | Template | Usual folder |
|---|---|---|
| FM-VSU-05 Notice of Meeting | [`templates/notice-of-meeting.md`](templates/notice-of-meeting.md) | `meetings/YYYY-MM-DD-short-name/` |
| FM-VSU-07 Attendance Sheet | [`templates/attendance-sheet.md`](templates/attendance-sheet.md) | `meetings/YYYY-MM-DD-short-name/` |
| FM-VSU-08 Minutes of Meeting (abridged) | [`templates/minutes-of-meeting.md`](templates/minutes-of-meeting.md) | `meetings/YYYY-MM-DD-short-name/` |
| FM-VSU-14 Activity Report | [`templates/activity-report.md`](templates/activity-report.md) | `meetings/YYYY-MM-DD-short-name/` |
| FM-VSU-13 Accomplishment Report | [`templates/accomplishment-report.md`](templates/accomplishment-report.md) | `reports/YYYY-MM-short-name/` |
| Documentation summary | [`templates/documentation-summary.md`](templates/documentation-summary.md) | `meetings/YYYY-MM-DD-short-name/` |
| Professional CV (replaces the PDS) | [`templates/cv-template.md`](templates/cv-template.md) | `personnel/cv/firstname-lastname/` |

## Labels

The office uses these labels. A copy made from the template may start with GitHub's default labels instead, so the focal person creates these once under [Labels](../../labels) → **New label** (setup guide, Part 3).

| Label | Use for |
|---|---|
| `office-task` | Added by the Issue form to every office task |
| `notice` | Notices of meeting |
| `documentation` | Documentation uploads and summaries, activity reports |
| `minutes` | Minutes of meetings |
| `personnel-records` | CVs and other personnel records |
| `report` | Accomplishment and other reports |
| `needs-revision` | The reviewer asked for changes |

## Help

- Workshop handouts: [participant materials](https://github.com/vsu-twg-for-agentic-workspaces/workshop-participant-materials), including the [capstone guide](https://github.com/vsu-twg-for-agentic-workspaces/workshop-participant-materials/blob/main/modules/module-4-project-management/capstone-guide.md), the [clerk guide](https://github.com/vsu-twg-for-agentic-workspaces/workshop-participant-materials/blob/main/modules/module-4-project-management/clerk-issue-guide.md), the [C-R-I-S-P prompt cheat sheet](https://github.com/vsu-twg-for-agentic-workspaces/workshop-participant-materials/blob/main/templates/prompt-cheatsheet.md), the [5-point AI review checklist](https://github.com/vsu-twg-for-agentic-workspaces/workshop-participant-materials/blob/main/templates/ai-review-checklist.md) and the [data privacy one-pager](https://github.com/vsu-twg-for-agentic-workspaces/workshop-participant-materials/blob/main/templates/data-privacy-one-pager.md)
- Office contact: [Focal person's position], [unitemail@vsu.edu.ph]
