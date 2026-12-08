# Use PARA-brain

Start with [Setup](setup.md). Use your Markdown editor for capture and review,
and your assistant to run the vault recipes.

## Find and capture notes

- Open **Home** and follow **Status** to active projects and areas. Use
  **Topics** to find notes by subject, or search for a phrase in your editor.
- Create new capture notes in `00-raw/`. Include the date and source, and
  check the file location before asking your assistant to file it.
- To save a web page, follow the [web clipper guide](../scripts/web-clipper/README.md).
  The clipper saves the capture to `00-raw/` for a later filing pass.

## Process the inbox

Give your assistant the capture, vault instructions, and relevant recipe. Name the capture files in
your request so you can verify the results individually.

```text
Read AGENTS.md, Librarian.md, and README.md. Use
System/prompts/translate.md and System/skills/capture-acceptance.md
to process the captures I name in 00-raw. I authorize filing those
captures and the related vault updates required by the recipes.
Report the saved note and original archive path for each capture,
along with any blocked steps. If you can't write, return a proposal.
```

Open the filed notes and compare them with their sources. Check
the links and any Home or topic index changes your assistant reports. Verify that the
originals are under `04-archive/raw/`. If the task returns a proposal, apply
and verify the accepted changes before counting the captures as filed.

## Work on projects

Ask your assistant to follow [project intake](../prompts/project-intake.md)
when starting a project, or [project digest](../prompts/project-digest.md)
to refresh an existing one. Name the project and the recent notes it should
use. Open the saved project note or README from Home to check the result.
For a read-only review, use [project review](../prompts/project-review.md).

## Review your day and week

Ask your assistant to run the [morning brief](../skills/morning-brief.md)
for daily priorities or [weekly synthesis](../prompts/weekly-synthesis.md)
for the past seven days. Name the relevant projects or areas. Ask your assistant to
cite the notes it used and flag any sources it couldn't read. Find additional
workflows in the [prompt menu](../prompts/README.md) and
[skill catalog](../skills/README.md).
