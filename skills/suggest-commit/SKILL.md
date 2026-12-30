---
name: suggest-commit
description: Suggest a conventional commit message from Git changes
---

Suggest a commit message from staged Git changes (or unstaged if nothing is staged) in a Markdown code block, following the guidelines:

## Commit Message Guidelines

### Style
- Use American English
- Do not hard-wrap lines
- Use backticks for literal technical text (including in the subject; e.g., commands, flags, paths, files, packages, env vars, keys, values)
- Keep official capitalization of product names, without backticks (e.g., Node.js, GitHub, Bun, tsdown)

### Format
```markdown
<type>(<scope>): <subject>

<body>

<breaking changes>

<footer>
```

`<type>` and `<subject>` are mandatory.

#### `type`
Best match: `feat`, `fix`, `refactor`, `perf`, `style`, `chore`, `build`, `test`, `ci`, `cd`, `docs`.

Use `style` for formatting, styling, and purely visual changes.

#### `scope`
Narrowest stable area (prefer feature or subsystem). Omit if unclear.

#### `subject`
- imperative mood
- lowercase (except proper nouns, acronyms, and product names)
- no trailing period
- prefer the outcome over implementation

#### `body`
Add if the reason or context needs explaining.

#### `breaking changes`
For breaking changes, add `!` before the colon in the header and add `BREAKING CHANGE: <description>` (for multiple changes, list them as bullets).

#### `footer`
Add issue/PR references if any: `Fixes/Closes/Refs #123`.

### Examples
```markdown
feat(playlist-sorting): auto-refresh grid on playlist rename

Monitor `browse/edit_playlist` requests and refresh the grid to reflect updated playlist names.

Closes #123
Closes #456
```

```markdown
feat(config)!: add support for multiple profiles with CLI `--profile` flag

BREAKING CHANGE: Changed alias for `prerelease` option to `P` to reserve `p` for the new `--profile` option.
```

```markdown
feat(empty-folders): add option to hide empty folders

Add a `hideEmptyFolders` setting (disabled by default) that hides folders containing no files at any depth.

Newly created folders stay visible and dimmed while being named, then hide once focus leaves them (with a 10-second fallback timeout). Emptiness is derived from the vault structure and cached, with invalidation on create, delete, and rename events.

Refs #123
```

```markdown
fix(sort-menu): detect the nested file explorer's sort menu in Obsidian 1.16 mobile

Obsidian 1.16 mobile places the `Sort` action in a submenu under `More` options. Identify the file explorer through the active drawer container and replace the submenu with Flexplorer's sort controls.
```

```markdown
test(cli): run tests without building the project

Use the `runCli` function instead of executing `dist/cli.js`.
```

```markdown
docs(credits): link to other closed labeled issues
```

```markdown
style(log): format sizes in bytes with aligned labels
```

```markdown
cd: use changelog entries as release notes
```