# PARA-brain advanced guide for Obsidian and Copilot Cowork

## 1 Detailed setup and source access

Use this reference in Microsoft Copilot Cowork with your PARA-brain folder in work OneDrive. It covers vault workflows, source access, maintenance and scheduled reviews.

### Check OneDrive when files seem missing

Your work OneDrive folder should contain PARA-brain, with Librarian.md, README.md, Home.md, System and the numbered folders directly inside. On Windows or Mac, select Always keep on this device and let syncing finish.

To check syncing, save a small dated note in 00-raw, then open OneDrive in your browser and confirm its contents. Saved files sync while OneDrive is running and connected. Deletions also sync. Use OneDrive Version history, where enabled, to recover an earlier version.

### Attach the vault in Cowork

In Cowork, use Add attachments → Attach cloud files and folders to select your PARA-brain folder from work OneDrive. If folder selection or access is limited, attach the individual instructions, recipe and source notes for the task.

To test access, ask: “Read Librarian.md and Home.md. Cite one filing rule and one actual Home heading. Identify anything you could not read.” Compare the answer with your files.

### Give Cowork your preferences

Attach [System/prompts/setup.md](../../../System/prompts/setup.md) and ask Cowork to follow it. Include your approved preferences in the task or attach a note with them. Review proposed profile changes and save them in the vault if you want to reuse them.

### Find the detail you need

Sections 2–3 cover captures and projects. Section 4 has review prompts. Sections 5–7 cover workflows, skills, maintenance and recovery. Section 8 covers Cowork scheduling.

## 2 Capture and file notes

Save meeting notes, links, research and ideas in 00-raw, with a capture date and source. Use Notepad on Windows or TextEdit in plain text mode on Mac; confirm the filename ends in .md.

For web pages, follow the web-clipper setup in the [usage guide](../usage.md). It saves captures to 00-raw. After OneDrive syncs, attach the captures in Cowork and use the filing prompt below.

| Location | What belongs there |
| --- | --- |
| 00-raw | Unprocessed captures |
| 00-wiki | Topic indexes pointing to filed notes |
| 01-projects | Work with a finish line |
| 02-areas | Ongoing responsibilities |
| 03-resources | Reference material and reports |
| 04-archive | Processed originals and inactive work |
| System | Instructions, skills, templates and tools |

### Prepare a filing proposal

For inbox processing, ask Cowork to follow [System/prompts/translate.md](../../../System/prompts/translate.md). Reference 00-raw and the relevant notes and indexes. Use the sample below when you want a filing proposal before any edits.

```text
Read the vault instructions and System/prompts/translate.md.
Propose filing for up to three captures from the 00-raw folder.
Read each full capture and relevant existing notes before merging.
Identify missing context and possible duplicates.
Give exact destinations, drafted notes or bounded merges, index
links, original archive destinations and Home.md changes.
Preserve substantive content, sources, dates and uncertainty.
Return proposals for review; do not claim changes were saved.
```

### Save and verify

1. Read the full capture and each merge target before saving. Keep a before-state copy and inventory substantive ideas, examples, qualifications and table details. Use [System/skills/capture-acceptance.md](../../../System/skills/capture-acceptance.md).

2. Save the accepted filing, then review it in a separate pass against the source and prior notes. Check source coverage, preservation, links, warranted indexes and the Home inventory. Use an independent checker when available and have the Librarian confirm the result.

3. Move the untouched original to a unique path under 04-archive/raw after filing. Keep task-only, unreadable or unresolved captures in 00-raw. Check that prior archive records and manual Home content are preserved.

4. Record PASS, REVISE or BLOCKED in the activity record, with the reviewer, evidence and any unresolved issues. Fix and recheck authorized issues, then continue the next eligible item in the agreed batch. Verify saved files and OneDrive sync.

Ask Cowork to compare the saved notes with the referenced captures using the acceptance recipe. Verify any file moves and changes against the exact OneDrive paths before recording the result.

## 3 Start and maintain projects

The ongoing care of your brain belongs in Areas, because it has no finish line. A work project belongs in Projects when it has an observable outcome. Run [System/prompts/project-intake.md](../../../System/prompts/project-intake.md) from your project folder. It uses [System/templates/project-note.md](../../../System/templates/project-note.md).

```text
Help me start a project using System/prompts/project-intake.md.
Ask together for any missing goal, start date, due date and whether
the due date is a firm deadline or a target. Reuse my answers.
Record dates as undecided when I say they are undecided.
Find matching records in the project folder before creating a note.
Draft one project note with a concrete finish line, a short action
checklist and a next action. Show its proposed path under
01-projects and the Home.md update. I will review and save them.
```

Answer with your project details. Save one initial note under 01-projects using the proposed filename. Promote it to a folder with a README.md only when a second substantive note is needed. Keep one current action list, or link to the live tracker your team already uses.

### Refresh progress after work

Ask Cowork to follow [System/prompts/project-digest.md](../../../System/prompts/project-digest.md) for the named project. Attach its current note and recent records. Preserve completed work and distinguish reported progress from verified outcomes. Use [System/prompts/home-digest.md](../../../System/prompts/home-digest.md) for the affected Home listing.

For a review without edits, use [System/prompts/project-review.md](../../../System/prompts/project-review.md). A completed checklist alone does not prove the project goal was achieved. Retire inactive work only after confirming the archive proposal.

### Daily and weekly routine

Daily, capture notes, read the review and file a small batch. Weekly, check the synthesis, project summaries, blockers and archive candidates. Save accepted changes and let OneDrive sync finish before switching devices.

## 4 Daily and weekly review prompts

Run these prompts in Cowork with the relevant vault files attached. For scheduled reviews, verify which sources the scheduled run can open. See section 8.

### Daily review prompt

```text
Read Librarian.md and README.md from my PARA-brain folder.
Run System/skills/morning-brief.md using the active notes.
Cite the notes, identify missing sources and report calendar access.
Return the brief in Cowork for review.
```

### Weekly review prompt

```text
Read Librarian.md and README.md from my PARA-brain folder.
Run System/prompts/weekly-synthesis.md for the past seven days.
Use the actual source notes, cite them and flag missing coverage.
Return the report in Cowork for review.
```

For calendar planning, ask Cowork to follow [System/skills/calendar-sync.md](../../../System/skills/calendar-sync.md) with a calendar source you authorize. In the review, ask it to flag any missing calendar access.

## 5 Core workflow reference

The vault uses Markdown recipes. Attach the named recipe and its sources in Cowork. If Cowork can read the sources but cannot save to the vault, ask for a report or filing proposal.

The following catalogs cover the user-facing recipes in [System/skills/README.md](../../../System/skills/README.md) and [System/prompts/README.md](../../../System/prompts/README.md). The examples show how to ask for each workflow from the vault.

| Workflow and recipe | What it does | Example request |
| --- | --- | --- |
| Setup — [System/prompts/setup.md](../../../System/prompts/setup.md) | Helps describe your working preferences | Help me summarize my note style and recurring topics for this Cowork task. |
| Project intake — [System/prompts/project-intake.md](../../../System/prompts/project-intake.md) | Defines a finish line, dates and initial actions | Help me start a project; ask together for missing goal and dates. |
| Inbox processing — [System/prompts/translate.md](../../../System/prompts/translate.md) | Proposes filing, merges, indexes and original preservation | Process the next three captures from 00-raw. |
| Project digest — [System/prompts/project-digest.md](../../../System/prompts/project-digest.md) | Brings one project or area summary current | Draft a status refresh from these project notes. |
| Project review — [System/prompts/project-review.md](../../../System/prompts/project-review.md) | Checks the goal, evidence, blockers and missing decisions | Review this project and report what needs a decision. |
| Home digest — [System/prompts/home-digest.md](../../../System/prompts/home-digest.md) | Refreshes Home's generated listing | Draft the generated Home section from these current records. |
| Vault audit — [System/prompts/audit.md](../../../System/prompts/audit.md) | Checks structure, links, duplicate content and filing | Audit this vault and report issues for review. |
| Archive sweep — [System/prompts/archive-sweep.md](../../../System/prompts/archive-sweep.md) | Identifies inactive work for confirmed retirement | Propose archive candidates and explain the evidence; wait for confirmation. |
| Weekly synthesis — [System/prompts/weekly-synthesis.md](../../../System/prompts/weekly-synthesis.md) | Finds supported themes, tensions and open questions | Review the last seven days and draft a weekly synthesis. |

Reports and reviews do not grant permission for repairs. Inbox processing, saved digests, Home updates and archive moves affect files when applied. Review those changes before saving them; retirement of active work needs explicit confirmation.

### Reusable invocation prompt

```text
Read the referenced vault instructions and the recipe I selected.
Find source notes in the PARA-brain folder and identify any
missing dependencies. Follow the recipe in proposal mode.
Return the result in chat, with citations and exact proposed paths
for anything to save. Do not claim file changes were applied.
```

## 6 Skills reference

| Skill and recipe | What it does | Example request |
| --- | --- | --- |
| Morning brief — [System/skills/morning-brief.md](../../../System/skills/morning-brief.md) | Identifies priorities, next actions, open loops and decisions | What matters today based on these active project notes? |
| Calendar sync — [System/skills/calendar-sync.md](../../../System/skills/calendar-sync.md) | Compares an authorized schedule with stated intentions | Compare my supplied calendar with these priorities and flag preparation needs. |
| Connection finder — [System/skills/connection-finder.md](../../../System/skills/connection-finder.md) | Finds insights from reading substantive notes together | Find supported connections between these notes; propose useful backlinks. |
| Pattern surfacing — [System/skills/pattern-surfacing.md](../../../System/skills/pattern-surfacing.md) | Finds recurring concerns in dated material | What concerns recur in my notes from the last fourteen days? |
| Belief tracker — [System/skills/belief-tracker.md](../../../System/skills/belief-tracker.md) | Compares evidence with beliefs you explicitly supplied | Does this new evidence confirm or challenge my stated theses? Suggest changes for review. |
| Claim ledger — [System/skills/claim-ledger.md](../../../System/skills/claim-ledger.md) | Compares source assertions and records contradictions | Compare these claims without choosing a winner; draft any ledger entries. |
| Maintenance — [System/skills/maintenance.md](../../../System/skills/maintenance.md) | Organizes a bounded batch of processing and repairs | Propose the next maintenance batch, starting with up to three captures. |
| Vault prompts — [System/skills/vault-prompts.md](../../../System/skills/vault-prompts.md) | Offers question answering, decision support, writing and reflection prompts | Answer my question from these notes, or draft an outline from my captured thinking. |
| Vault transaction — [System/skills/vault-transaction.md](../../../System/skills/vault-transaction.md) | Provides preservation and verification steps for multi-file work | Prepare a scoped change plan and verification checklist before this merge. |
| Note templates — [System/templates/README.md](../../../System/templates/README.md) | Provides shapes for projects, areas, sources, decisions and reflections | Choose the appropriate template for this decision note and draft it. |

### Supply the right evidence

For connections and patterns, provide actual substantive notes with dates. Generated summaries alone are insufficient. For belief tracking, supply your own stated theses; a saved article does not establish that you agree with it. For source comparisons, preserve each source's attribution and uncertainty.

For the calendar skill, provide the schedule details and priorities you want Cowork to review. Ask it to flag missing calendar information.

The transaction recipe helps Cowork plan changes across files and explain how to check them. Review its proposed changes and save the accepted drafts in OneDrive.

## 7 Maintain and troubleshoot your brain

For maintenance, use [System/skills/maintenance.md](../../../System/skills/maintenance.md) with a defined batch size and scope.

```text
Read the vault instructions and System/skills/maintenance.md.
Propose a maintenance batch for up to three captures from 00-raw
and related live notes. Use the vault recipes and give exact paths,
edits and verification steps. Preserve raw and archived records.
Leave archive retirement and belief changes for my decision.
Name missing sources. I will review and apply accepted edits.
```

### Update the setup safely

When adopting an updated starter, download it into a separate folder. Attach the changed instructions and templates from both copies in Cowork and ask it to compare them. Keep a dated copy before applying changes and preserve your notes, Home content and indexes.

Keep the starter and working vault in separate folders. After saving changes, check that Cowork can read the updated files and review their references in any affected Cowork schedules.

### Resolve common problems

| Problem | What to check |
| --- | --- |
| Cowork cannot find a file or has stale context | Check the folder reference, permissions and OneDrive sync. Verify that the task can open the latest file. |
| A review missed a project | Check whether the task can find the current project note in its folder, then rerun the review. |
| Cowork reports a saved change | Open the exact destination and verify the change. Apply the reviewed draft yourself if it is absent. |
| An unwanted edit synced | Preserve a copy of the current file, then inspect OneDrive Version history before restoring an earlier version. |

## 8 Schedule daily and weekly Cowork reviews

Schedule reviews of your referenced OneDrive files in Cowork. Choose a cadence and timezone that fit your team.

### Create and test each task

1. Start a Cowork task and attach the PARA-brain folder or the notes and recipe needed for the daily prompt in section 4.

2. Run the daily prompt manually first. Check the citations and confirm Cowork could open the referenced notes and recipe.

3. Ask Cowork to run the same review on your preferred days, time and timezone. Review the draft schedule and activate it only when you’re ready.

4. Repeat for the weekly prompt and confirm Cowork can reach the notes for the review period.

5. Use Automations to review the schedule and its runs. If offered, use Activate and run now to inspect the result immediately.

6. Check the first timed run and verify that it can read new notes and the current workflow recipe.

Verify the scheduled run’s source access separately. If it can’t open the files it needs, attach the relevant files in a manual Cowork task.

### Know what the task produces

Review the report and its sources in Cowork. Save accepted updates to your OneDrive vault and keep the schedule’s references current as projects change.

If Automations is unavailable for your work account, run the daily and weekly prompts manually in Cowork.

Microsoft Learn: Use Copilot Cowork
