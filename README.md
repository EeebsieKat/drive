# Team Drive — a Google-Drive-style app for GitHub Pages

A static, no-backend file drive. Host it on GitHub Pages, point it at a public
repository, and you get:

- **Public browsing** — anyone with the link can view and download files in a
  clean dark UI (grid/list, search, sort, breadcrumbs)
- **In-app previews** — PNG/images, **.glb 3D models** (three.js viewer with
  orbit + auto-rotate), .bbmodel (pretty JSON), .gdscript/.cs/code with syntax
  highlighting, audio, video, PDF
- **Trusted uploads** — collaborators unlock with their own GitHub token,
  optionally gated by a username **allowlist** you control
- **Full management** — upload (drag & drop, multi-file, whole folders),
  create/rename/move/delete, conflict resolution (overwrite / keep both / skip)

Your files live in a plain GitHub repository. Nothing else. Git history is your
version history and trash bin.

---

## 1. Publish the app (2 minutes)

1. Create a new **public** repository named `drive`.
2. Upload every file in this folder to the repo's root
   (drag-and-drop on github.com works, or `git add . && git commit && git push`).
   Keep the `.nojekyll` file — it's required so GitHub serves the `_next/` folder.
3. Repo **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
4. Wait ~1 minute, open **https://your-username.github.io/drive/**

## 2. Create the file storage repo

1. Create another public repository, e.g. `project-files`
   (this is where uploads are stored — keep it separate from the app repo).
2. Open your drive → the setup screen asks for **owner / repo / branch**.
   Enter `your-username` / `project-files` / `main` and connect.

   > Settings are saved in your browser. To set a **default for everyone**,
   > edit `config.json` (see below) and commit.

## 3. Invite editors

1. On the storage repo: **Settings → Collaborators → Add people** → add your
   teammates' GitHub accounts (they need write access to upload).
2. Each editor creates a fine-grained token:
   **https://github.com/settings/personal-access-tokens/new**
   - Repository access → *Only select repositories* → your storage repo
   - Permissions → Repository → **Contents: Read and write**
   - Permissions → Account → **Profile: Read** (so the drive can verify who they are)
3. In the drive, click **Unlock editor access** and paste the token.
   (Classic tokens work too: `public_repo` + `read:user` scopes.)

Tokens are stored only in each editor's browser (localStorage) and are sent
directly to GitHub — this site has no backend.

## 4. Lock it down with an allowlist (optional but recommended)

Edit `config.json` and list the GitHub usernames allowed to unlock:

```json
"allowlist": ["alice", "bob", "carol"]
```

Now even a valid token is rejected unless its account is on the list. Remove a
name + revoke their collaborator access to cut someone off.

---

## config.json reference

| Field | Meaning | Default |
|---|---|---|
| `title` | Shown in the sidebar and browser tab | `Team Drive` |
| `description` | Small subtitle under the title | — |
| `owner` | GitHub user/org owning the storage repo | *(empty = setup screen)* |
| `repo` | Storage repository name | *(empty = setup screen)* |
| `branch` | Branch to read/write | `main` |
| `root` | Sub-folder used as drive root (`""` = whole repo) | `""` |
| `allowlist` | GitHub logins that may unlock editing (`[]` = any collaborator) | `[]` |
| `maxUploadMB` | Soft warning threshold for big uploads | `40` |
| `apiBase` / `rawBase` | API overrides (GitHub Enterprise, proxies) | GitHub defaults |

URL parameters override everything (great for sharing a specific drive):
`?owner=USER&repo=REPO&branch=BRANCH&root=FOLDER&allowlist=a,b`

---

## Organizing files: multi-select & drag-and-drop

The drive works like Google Drive / your file manager:

- **Select**: click an item. **Add to selection**: Ctrl+click (⌘+click on Mac).
  **Range**: Shift+click. **Select everything**: Ctrl+A (⌘+A). **Clear**:
  Esc, or click empty space, or the ✕ on the selection bar.
- **Selection bar**: whenever something is selected, a floating bar appears
  with **Download** (files only — folders are skipped), **Rename** (single
  item), **Move** and **Delete**.
- **Move by dragging**: drag any selected item(s) onto a folder, onto a
  breadcrumb, onto “All files” in the sidebar, or onto empty space to move
  them into the folder you have open. A folder glows teal when it's a valid
  drop target; dragging multiple items shows a count badge.
- Moves, renames and deletes of many files land in **one atomic git commit**
  (a multi-file move is a single revertable change), and name clashes at the
  destination are refused with a clear message instead of overwriting.
- **Keyboard**: Enter opens, Space toggles selection, Delete/Backspace opens
  the delete confirmation, Esc clears the selection.

---

## Notes & limits

- **Anonymous viewers** share GitHub's 60 requests/hour/IP API limit. The app
  caches the file tree, and unlocking with a token raises it to 5,000/hour.
  File downloads/previews go through GitHub's CDN and are not rate-limited.
- **Upload size**: the GitHub Contents API is happiest under ~40 MB per file.
- **Deleted files** can always be recovered from the repo's git history.
- **Renaming the app repo** (or hosting it somewhere other than
  `username.github.io/drive/`) requires a rebuild with the matching base path —
  see `drive-source.zip` → `BUILD.md`. Or just ask for a rebuilt copy.

## What's inside

| File | Purpose |
|---|---|
| `index.html`, `_next/` | The app (Next.js static export) |
| `config.json` | Editable settings — no rebuild needed |
| `.nojekyll` | Required so GitHub Pages serves `_next/` |
| `favicon.svg`, `robots.txt` | Icons & crawler rules |
