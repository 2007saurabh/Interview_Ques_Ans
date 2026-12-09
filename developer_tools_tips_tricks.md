# Developer Tools, Tips & Productivity Tricks

A practical reference guide covering terminal workflows, Git power moves, browser DevTools, IDE shortcuts, and debugging habits that save hours every week.

---

## 1. Git & Version Control Power Moves

* **Undo the last commit without losing changes:**
  ```bash
  git reset --soft HEAD~1
  ```
* **Amend the last commit message or add forgotten files:**
  ```bash
  git add forgotten-file.js
  git commit --amend --no-edit
  ```
* **Find the exact commit that introduced a bug (`git bisect`):**
  ```bash
  git bisect start
  git bisect bad                 # Current commit is broken
  git bisect good v1.2.0         # Known working tag/commit
  # Git checks out midpoints; mark each with `git bisect good` or `git bisect bad`
  git bisect reset               # Exit when finished
  ```
* **Clean, readable commit graph in the terminal:**
  ```bash
  git log --oneline --graph --decorate --all
  ```
* **Stash untracked files along with tracked changes:**
  ```bash
  git stash push -u -m "WIP: feature work"
  ```
* **Switch back to the previous branch quickly:**
  ```bash
  git checkout -
  ```

---

## 2. Advanced Git: Interactive Rebase, Cherry-Pick & Reflog Recovery

### Interactive Rebase (`git rebase -i`)
Rewrite, squash, reorder, or clean up commit history before merging a feature branch into `main`:
```bash
git rebase -i HEAD~4
```
Inside the interactive editor, replace `pick` with one of the following actions:
* `reword` (`r`): Keep the commit changes, but edit the commit message.
* `squash` (`s`): Combine the commit into the previous commit and merge their messages.
* `fixup` (`f`): Combine the commit into the previous commit and discard its message.
* `drop` (`d`): Completely remove the commit from history.
* `edit` (`e`): Pause rebasing at that commit to modify files or split it into multiple commits (`git commit --amend`, then `git rebase --continue`).

> **Golden Rule:** Never rebase commits that have already been pushed to a shared public branch. If updating your own feature branch after a rebase, use `git push --force-with-lease` instead of `--force` so you never overwrite someone else's commits.

### Cherry-Pick (`git cherry-pick`)
Apply a specific commit from one branch onto your current branch without merging the entire branch—ideal for hotfixes:
```bash
# Apply a single commit onto the current branch
git cherry-pick <commit-hash>

# Apply a range of commits (exclusive of start-hash)
git cherry-pick <start-hash>..<end-hash>

# Stage the changes without automatically creating a commit
git cherry-pick -n <commit-hash>
```
If a merge conflict occurs during cherry-picking, resolve the files, run `git add <file>`, and finish with `git cherry-pick --continue` (or cancel via `git cherry-pick --abort`).

### Reflog Recovery (`git reflog`)
Git records every movement of `HEAD` locally for ~30–90 days—even after a hard reset, deleted branch, or botched rebase:
```bash
# View chronological log of where HEAD has pointed
git reflog

# Example output:
# a1b2c3d HEAD@{0}: reset: moving to HEAD~3
# e4f5g6h HEAD@{1}: commit: Add JWT authentication middleware
```
* **Recover lost commits after `git reset --hard`:**
  ```bash
  git reset --hard HEAD@{1}
  ```
* **Restore an accidentally deleted branch:**
  ```bash
  git checkout -b recovered-branch <commit-hash-before-deletion>
  ```
* **Undo a messy rebase:** Find the `HEAD@{n}` entry right before `rebase (start)` in `git reflog` and run `git reset --hard HEAD@{n}`.

---

## 3. Terminal & CLI Productivity

| Tool | Replaces | Why Use It |
| :--- | :--- | :--- |
| **`ripgrep` (`rg`)** | `grep` | Blazingly fast recursive search; respects `.gitignore` automatically. |
| **`fd`** | `find` | Simpler syntax (`fd pattern`), colorized output, ignores `.git` by default. |
| **`bat`** | `cat` | Syntax highlighting, line numbers, and Git diff indicators in the terminal. |
| **`fzf`** | Manual history search | Interactive fuzzy finder for command history (`Ctrl+R`), files, and branches. |
| **`jq`** | Manual JSON reading | Parse, filter, and pretty-print JSON responses from `curl` (`curl -s url | jq .`). |
| **`tldr`** | Long `man` pages | Concise, example-driven command cheat sheets. |

### Handy Shell Tricks
* **Re-run the previous command with `sudo`:**
  ```bash
  sudo !!
  ```
* **Jump back to your previous working directory:**
  ```bash
  cd -
  ```
* **Quickly serve any folder over HTTP for local testing:**
  ```bash
  python3 -m http.server 8000
  ```
* **Find which process is blocking a port (e.g., port 3000):**
  ```bash
  # Linux / macOS
  lsof -i :3000

  # Windows (PowerShell)
  Get-NetTCPConnection -LocalPort 3000
  ```

---

## 4. Browser DevTools Hidden Gems

* **Command Menu (`Ctrl+Shift+P` / `Cmd+Shift+P`):** Works just like VS Code—type `screenshot` to capture a full-page or node-only screenshot, or `rendering` to emulate dark mode and reduced motion.
* **Console Shortcuts:**
  * `$0` — References the currently selected DOM element in the **Elements** panel (`$1` is the previously selected one).
  * `$$('selector')` — Shorthand for `Array.from(document.querySelectorAll('selector'))`.
  * `copy(object)` — Copies any console object or JSON payload straight to your system clipboard.
  * `monitorEvents($0, 'click')` — Logs every click event fired on the selected element.
* **Network Tab Tricks:**
  * **Replay XHR/Fetch:** Right-click any API request -> **Replay XHR** to re-trigger it without reloading the page.
  * **Copy as cURL / fetch:** Right-click a request -> **Copy** -> **Copy as fetch** to test or modify API calls directly in the console.
  * **Throttle Network:** Simulate `Slow 3G` or `Offline` modes to test loading states and error boundaries.
* **Logpoints (Zero-Code Breakpoints):** Right-click a line number in the **Sources** panel -> **Add logpoint** to print variable values without adding `console.log()` to your source code.

---

## 5. VS Code & Editor Efficiency

* **Multi-Cursor Editing:**
  * `Ctrl+D` (`Cmd+D` on Mac): Select the next occurrence of the current word.
  * `Alt+Click` (`Option+Click`): Place multiple cursors manually anywhere.
  * `Shift+Alt+I`: Add a cursor to the end of every selected line.
* **Navigation & Refactoring:**
  * `Ctrl+P` (`Cmd+P`): Quick-open files by name; append `:42` to jump directly to line 42.
  * `F2`: Smart symbol rename across all files in the workspace.
  * `Alt+Up / Down`: Move the current line or selected block up/down.
  * `Ctrl+\``: Toggle the integrated terminal.
* **Zen Mode (`Ctrl+K Z`):** Hides sidebars, tabs, and status bars for distraction-free coding.

---

## 6. Debugging & API Testing Habits

1. **Rubber Duck Debugging:** Explain the problem out loud line-by-line; you will often spot faulty assumptions before finishing the explanation.
2. **Binary Search Your Code:** When logs aren't clear, comment out or isolate half the pipeline to narrow down where state mutates unexpectedly.
3. **Use `console.table()`:** When inspecting arrays of objects in JavaScript, `console.table(users)` renders a clean, sortable grid instead of nested expandable trees.
4. **Measure Execution Time:** Wrap slow functions in `console.time('label')` and `console.timeEnd('label')` for instant micro-benchmarking.
5. **Diff Everything:** Keep a diff tool (`git diff`, VS Code `Compare Active File With...`, or `diff -u`) handy to compare working vs. broken configs.
