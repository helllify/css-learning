---
name: apply-course-section
description: Use when the user starts a new course section in the css-learning repo, adds a resources/sectionNN folder of course zips, or asks to apply, add or commit the course's code or lesson zips to uHostApp. Takes the section number, for example "03".
---

# Apply a course section to uHostApp

The repo holds two versions of the uHost course project:

- **Repo root:** the user's own hands-on code. Never change it here.
- **`uHostApp/`:** the course's finished code, one commit per lesson zip.

Course downloads are saved in `resources/`, which git ignores. The user puts each section's lesson zips in their own folder, `resources/sectionNN/` (for example `resources/section03/`). Assignment zips and theory PDFs stay at the top of `resources/`, and this skill never uses them.

Each section gets its own branch, `sectionNN`, created from `main`. The user pushes it, opens a pull request and merges it into `main` themselves.

All commands run from the repo root: `cd "$(git rev-parse --show-toplevel)"` first.

## Steps

### 1. Check the starting point

Get the section number from the user's message, as two digits (`03`). If it isn't there, ask for it. The zips must be in `resources/section03/`. If that folder is missing or has no zips, stop and tell the user where to put them.

```bash
git status --porcelain        # must be empty
git branch --show-current     # must be main
git fetch origin && git status -sb   # main must not be behind origin/main
```

If any check fails, stop and tell the user what's wrong. Don't stash, reset or pull on your own. Then create the branch:

```bash
git switch -c section03
```

If that branch already exists, ask the user what to do before going on.

### 2. List the section's zips

Use every `.zip` in `resources/section03/`, sorted by the lesson number in the name (the `NN` in `name-NN-...`):

```bash
ls resources/section03/*.zip | sort
```

If a zip there has `assignment` in its name, skip it and tell the user, since assignments belong at the top of `resources/`. Show the user the list in order before applying anything.

### 3. Apply each zip, one commit per zip

**a. Extract it to a new empty temporary folder**, never inside the repo:

```bash
T=$(mktemp -d) && unzip -q resources/section03/<zip> -d "$T"
rm -rf "$T/__MACOSX"; find "$T" -name '._*' -delete
```

If everything is inside one top-level folder, that folder becomes the root. Look at the files before using them: list them and read every text file. Stop and ask the user if anything is unexpected, such as executables, scripts besides course `.js`, absolute paths or `..` paths.

**b. Replace `uHostApp/` with the zip's contents:**

```bash
git rm -rq --ignore-unmatch uHostApp
mkdir -p uHostApp && cp -R "$T"/. uHostApp/
git add -A uHostApp
git diff --cached --stat
```

If nothing is staged, the zip matches the current `uHostApp` (a section's starting code often equals the last section's finished code). Skip the commit and mention it in the summary.

**c. Read the staged diff and write the commit message** in a temporary file, then run `git commit -F <file>`:

```
<What the lesson does, in the imperative> (lesson NN)

<One sentence of context, then bullet points that list what changed
in which file, and explain the CSS concept it shows (selectors,
specificity, inheritance, box model, ...). Say why the result looks
the way it does, not just what the code says.>

Course-Zip: section03/<exact zip file name>
Co-Authored-By: <the attribution line from the session instructions>
```

`NN` is the lesson number from the zip name. Write the body from the diff, not from the zip name. Wrap lines at about 72 characters.

**d. Check it:**

```bash
diff -r "$T" uHostApp && echo match
```

If they don't match, stop and tell the user.

### 4. Finish

```bash
git diff --stat main -- . ':!uHostApp'   # must print nothing: root files unchanged
git log --oneline main..HEAD
```

Don't push. Give the user:

- the commit list
- any zips you skipped, and why
- the push command: `git push -u origin section03`
- a reminder to open a pull request and merge it into `main` when the section is done

## Common mistakes

| Mistake | Instead |
|---|---|
| Using zips from the top of `resources/` or another section's folder | Only use `resources/sectionNN/` for the section asked for |
| Copying zip files into the repo root | Only write inside `uHostApp/` |
| Adding the zip's files on top of the old `uHostApp` | Remove `uHostApp` first, so files the lesson deleted are removed too |
| Moving or applying assignment zips | Leave them at the top of `resources/`; the user solves them as their own code |
| One commit for several zips | One zip = one commit |
| A vague message like "Lesson 3" | Name the change and explain the CSS concept |
| Branching from the previous section branch | Always branch from an up-to-date `main` |
