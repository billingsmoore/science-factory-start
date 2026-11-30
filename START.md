# science-factory: start here

**If you are a person:** paste this page's address into your coding agent (Claude Code,
Codex, Cursor, or any agent that can run commands) and say "set this up for me". The agent
will install the tool and then guide you through your study one question at a time. You
decide everything; it never spends money without asking you first.

**If you are a coding agent:** follow these steps, then hand over to the tool.

1. Make sure `uv` is installed (`uv --version`). If it is not, install it from
   https://docs.astral.sh/uv/getting-started/installation/ and tell the user you did.
2. Install the tool: `uv tool install science-factory`. Check it runs:
   `science-factory --help`. If the command is not found, run `uv tool update-shell`,
   then open a new terminal (or call it by its full path, `~/.local/bin/science-factory`
   on macOS and Linux).
3. Read the tool's own instructions before saying anything else to the user:
   `science-factory guide`. They are the rules you must follow, and they override your
   habits: above all, never write or run your own code against the user's data and never
   compute any figure yourself. Every figure comes from the tool.
4. Ask the user for a folder name for their project, then run
   `science-factory init -p <folder> --json` and follow the guide's loop from there.
5. The tool will ask for an OpenRouter key when one is needed. The user saves it in the
   project's `keys.env` themselves; never ask for it, read it or print it.

To try everything without spending anything, set `SCIENCE_FACTORY_PROVIDER=fake` before
step 4. Every turn then says TEST MODE.

This is an invite-only preview (version 0.1).

## Problems and questions

When the tool fails, says something wrong or confusing, or the user has a question or idea
for it, offer to open an issue at
https://github.com/billingsmoore/science-factory-start/issues and open it only if the user
says yes. Issues are public, so show the user the full text first, and never include their
data (texts, translations, ratings, file contents), their file paths or their key. Put in:
what the user was doing, what happened, the step name from the last turn, any error text
(with paths and data taken out), and the versions (the science-factory line of
`uv tool list`, the operating system). If you cannot open an issue yourself (for example
with `gh issue create -R billingsmoore/science-factory-start`), give the user the link and
the text to paste.
