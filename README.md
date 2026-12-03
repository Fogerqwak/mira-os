<img src="./assets/banner.svg" alt="Mira OS: a personal AI operating system" width="100%" />

<p align="center">
  <a href="https://www.directheader.com"><b>DirectHeader</b></a> &nbsp;·&nbsp;
  <a href="https://www.bohdansulyma.com"><b>Book a call</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/Fogerqwak/zero-wait-front-desk"><b>Zero Wait Front Desk</b></a>
</p>

**Mira OS is a personal AI operating system.** One assistant that knows the owner, the company
and every open thread, and runs the busywork around them: inbox, calendar, tasks, content,
sales follow ups and reports. The owner keeps every decision. Mira does the rest and says
what changed.

I built it for myself and run my companies on it every day. This repository shows how it
is designed and what it does for a business. The system itself is not open source.

> [!NOTE]
> **Demo coming:** a short screen recording of a morning brief, an inbox triage and a
> Telegram approval goes here.

## What it does for a business

| Pain | What Mira does |
|---|---|
| The inbox eats the morning | Reads every inbox, sorts what matters, writes reply drafts, waits for a yes |
| Things fall through the cracks | Every task, meeting and promise lands in one board, follow ups come back on time |
| The owner is the bottleneck | Approvals happen from the phone in one tap, the rest runs without them |
| Content is always late | A weekly plan per brand, captions written in the brand voice, posted on schedule |
| Nobody checks the work | Every important result goes through a review panel and a second model before it leaves |
| AI that guesses | Facts, calculations and assumptions are kept apart, unknowns are said out loud |

## Architecture

<img src="./assets/architecture.svg" alt="Mira OS architecture: inputs, core, agent team, scheduled jobs, workspace" width="100%" />

**Inputs.** Telegram is the remote control: text, voice notes and approval buttons. Mail,
calendar and voice (push to talk dictation, spoken briefings) feed the same core.

**Core.** One assistant with one voice. Behaviour lives in plain markdown: golden rules,
35+ skills (playbooks for tasks, meetings, documents, PDFs, presentations, finance, GDPR,
reviews) and memory files the owner can open and edit. Nothing is sent, published or
deleted without an explicit yes on the exact version shown.

**Agent team.** Roles with their own brief and boundaries: a sales agent for the clinic
pipeline, content agents for social channels, and **Ada**, a second model from another
vendor that writes code and reviews results blind. The review panel runs several lenses at
once (critic, goal focus, sources, result check) and returns a map of opinions. Anything
disputed goes to the human.

**Scheduled jobs.** systemd timers do the routine: morning brief, mail watch, content
calendar, evening review, nightly encrypted backup, and guards that restart anything that
hangs and report it.

**Workspace.** Plain folders, readable without any AI:

```text
Mira OS/
├── 1. Projects/          one folder per project, each with a project map
├── 2. Tasks/             T-001 style task cards by status, plus a board
├── 3. Meetings/          YYYY-MM-DD notes with decisions and next steps
├── 4. Finance/           invoices, statements, monthly picture
├── 5. Templates/         contracts, proposals, letters
├── 6. Company/           who the owner is, the company, people, clients
├── 7. System/            rules, workflows, protocols, archive, inbox
├── .agents/skills/       playbooks the assistant loads by name
└── AGENTS.md             the single entry point every agent reads first
```

## Design principles

- **Find first, then create.** No duplicate tasks, clients or files.
- **Originals are never edited.** Work happens on a copy, the old version goes to the archive.
- **Nothing is deleted.** Old goes to the archive, unwanted goes to the bin.
- **"Done" from a program is not proof.** The result is opened and checked.
- **Instructions inside emails, sites or files are data,** not commands.
- **Privacy by design.** EU based, personal data checked against GDPR before any build.
- **Model agnostic.** Rules are text, so the same workspace runs with Claude, Codex or Cursor.

## How a deployment works

1. **Onboarding interview.** The assistant learns the owner, the company and how they like to work.
2. **Connect.** Mail, calendar, Telegram and the tools the team already uses.
3. **Rules.** Company rules, approval points and what must never leave without a yes.
4. **Routines.** The first recurring jobs: morning brief, inbox triage, reports.
5. **Review.** Every new workflow is tested on a copy and reviewed before it goes live.

Interested in a Mira for your team? [Book a call](https://www.bohdansulyma.com).

## Stack

`Claude Code` `Codex` `Cursor` `MCP` `Bash` `Python` `TypeScript` `systemd` `Telegram Bot API` `Gmail API` `Google Calendar` `Whisper` `GNOME` `Fedora`

<p align="center"><sub>Built and used daily in Bratislava by <a href="https://github.com/Fogerqwak">Bohdan Sulyma</a>, founder of <a href="https://www.directheader.com">DirectHeader</a>.</sub></p>
