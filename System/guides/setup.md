# Set up PARA-brain

## Open your vault

Copy or extract the starter into a local folder you can edit. Open the folder
that directly contains `Librarian.md`, `Home.md`, `00-raw/`, and `System/`.
Open `Home.md` in your Markdown editor. In Obsidian, use **Open folder as vault**
and select that folder. For easier capture, optionally bookmark Home and
`00-raw/`, set `00-raw` as the default location for new notes, and point
Obsidian’s Templates plugin at `System/templates`.

## Give your assistant access

| If you use | Open or share the vault |
| --- | --- |
| ChatGPT Work or Codex desktop | Open the local vault folder in a desktop task with local access. Grant access to the folder, then test it below. |
| Microsoft Copilot | Provide the instructions, recipe, and notes the task needs. In Cowork, upload those files from your computer or reference files from work OneDrive or SharePoint if you already use them. Keep the local folder as your working copy if you’re uploading files. |
| Another assistant | Open the vault folder if supported, or attach the instructions, recipe, and relevant notes. |

[OpenAI Work and Codex documentation](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) ·
[Microsoft Cowork documentation](https://learn.microsoft.com/en-us/copilot/cowork/use-cowork)

## Verify access

Ask the assistant to run this read check.

```text
Read AGENTS.md, Librarian.md, README.md, and Home.md in the local vault.
Quote one filing rule and one heading from Home.md. List the Markdown
files you can see in 00-raw, or say it is empty. Name any paths you
could not read. Do not change any files.
```

Compare the answer with your files. If the assistant cannot open the folder,
give it the specific files it needs. When using attachments, provide fresh
copies after editing. Use the [usage guide](usage.md) for a first inbox pass.
Check any reported write in your actual vault. If the assistant can only
read attachments or cannot save changes, have it return a proposal with
exact paths and apply the reviewed changes in your editor.

For optional owner preferences, use the
[setup prompt](../prompts/setup.md). For the OneDrive training setup and
Cowork scheduling, see the [Cowork reference](obsidian-cowork/advanced.md).
