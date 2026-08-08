# Git Workflow Cheat Sheet

Quick reference for the basic Git loop: edit → stage → commit → push.

## The Three Core Commands

| Command | What it does | Analogy |
|---|---|---|
| `git add <file>` | Marks a file as ready to be included in the next snapshot | Putting a document in an envelope |
| `git commit -m "message"` | Saves the staged snapshot to your local history | Sealing and dating the envelope |
| `git push` | Uploads your local commits to GitHub (the `origin` remote) | Mailing the envelope |

Nothing leaves your computer until you run `git push`. `add` and `commit` are both local-only.

## The Full Loop

```bash
git status                        # see what's changed
git add <filename>                # stage a specific file
git add .                         # or: stage everything changed
git commit -m "describe the why"  # save a snapshot locally
git push                          # upload commits to GitHub
```

Run `git status` liberally — it always tells you what state you're in and often
suggests the next command to run.

## Useful checks

```bash
git status           # what's staged / modified / untracked right now
git log --oneline    # history of commits, newest first
git remote -v        # which remote(s) this repo is connected to
```

## Notes on specific commands

- `git add` with no filename does nothing — you must tell it what to stage
  (`git add <file>` or `git add .`).
- `git commit` with no `-m` tries to open a text editor for the message. Always
  use `git commit -m "message"` to avoid that.
- A file only shows up under `git add` if it's **new** (untracked) or
  **modified** since its last commit. If nothing changed, there's nothing to add.

## Editing files in VS Code

1. **File → Open Folder...** and select this project folder.
2. Click a file in the Explorer sidebar, edit it, then `Cmd+S` to save.
3. Open the **Source Control** panel (branch icon, or `Cmd+Shift+G`) to see
   changes — this is the visual equivalent of `git status`.
   - Hover a file, click **+** to stage it (same as `git add`).
   - Type a message at the top, click **✓ Commit** (same as `git commit -m`).
   - Click **Sync Changes** / **Push** (same as `git push`).

The terminal and the VS Code Source Control panel operate on the same repo —
changes made in one show up in the other.

## Authentication (already set up for this repo)

This repo pushes over HTTPS to GitHub, authenticated via a Personal Access
Token stored in the **macOS Keychain** (using `git config --global
credential.helper osxkeychain`). Once stored, `git push` should not prompt for
credentials again on this machine.

If push ever asks for a username/password again, or fails with a 403/401:

1. Generate a new token at https://github.com/settings/tokens (needs `repo` scope).
2. Store it in the Keychain without ever typing it into a prompt:
   ```bash
   printf 'protocol=https\nhost=github.com\nusername=<your-github-username>\npassword=<new-token>\n\n' | git credential approve
   ```
3. Try `git push` again.

**Security note:** never paste a token into a chat, doc, or commit — treat any
token that was ever shown in plaintext as compromised and revoke it.
