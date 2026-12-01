---
title: I built a keyboard-driven code editor in JavaFX, and AI has been key to building it
published: false
description: "An open-source, keyboard-driven code editor on JDK 25 and JavaFX 27: what it does, and the checks that keep a mostly AI-written codebase in shape."
tags: java, showdev, ai, opensource
cover_image: https://www.adeleon.dev/media/editora/cover.png
canonical_url: https://www.adeleon.dev/blog/editora/
---

I've been building a text editor in one form or another since last year. Six months ago it became a
real repository with its first commit, and today it's [Editora](https://editora-project.dev) 0.30.1: a
keyboard-driven, cross-platform programmer's editor on **JDK 25**, **JavaFX 27** and
[RichTextFX](https://github.com/FXMisc/RichTextFX), MIT-licensed, with installers for Linux, macOS
and Windows.

More than 90% of the non-merge commits on `master`, out of over 4,000, are co-authored by
[Claude Code](https://claude.com/claude-code). The second half of this post is about how that works.

![Editora editing a Java file, with the Project tree on the right](https://editora-project.dev/screenshots/hero/editor.jpg)

## Why another editor, and why JavaFX?

I wanted a fast, keyboard-first editor that borrows the best ideas I've used elsewhere, rather than
copying any one of them:

- **From Emacs:** every action is a named command, any command can be bound to any key, plus the kill
  ring, narrowing and keyboard macros.
- **From Sublime Text:** the command palette and multiple cursors.
- **From VS Code:** the Language Server and Debug Adapter Protocols it introduced, and editor groups.
- **From IntelliJ IDEA:** Search Everywhere, Local History, peek definition, run configurations and a lot
  of the Git tooling.

It isn't Emacs, though. You can't rewrite the editor from inside itself in Lisp. Plugins are Java
jars written against a versioned API, and plugin support is still alpha.

I also wanted to see how far a modern Java desktop stack can go, and it goes a long way. JDK 25
starts quickly with an AOT cache, `jpackage` builds native installers with a bundled runtime, and
JavaFX with a decent stylesheet looks like a current desktop app.

On Linux the packaged build opens
its window in about a second and idles at around 600 MB. A big Java project with jdtls attached adds
about another gigabyte, most of it jdtls. Files under about 50,000 lines get everything,
language server included. Past that the language server stops, from about 200,000 lines or 16 MB a
file opens in a lighter large-file mode without highlighting or undo, and from about 50 MB it opens
read-only.

## What it does

A few parts that I like the most: the Project Map; the Doctor, which tells you exactly which outside
tool is missing; switching keymaps live; and a palette that shows why a command can't run instead of
hiding it.

### The Project Map

This is my favorite feature, and it's still in beta. The Map shows your project on a canvas in a window of its own: one column
per folder, the selected file's structure in the next column over, and read-only code cards for reading
code without losing your place in the editor. From a card you can follow definitions and callers, open
type hierarchies, and see problems, recent changes and the debugger's current line. Save files as a
**working set**, or record a path through the code as a **trail** and play it back later, which is handy
for showing someone how a feature is wired. If you remember the Code Bubbles research IDE, the Map is in
the same spirit.

![The Project Map: the folder columns down to Pricing.java with its context menu open, a preview card of Pricing.java, and cards for checkout() and the callers of apply()](https://www.adeleon.dev/media/editora/project-map.png)

### The command palette and five keymaps

Every action is a registered command, so every menu item and button can also have a key. The palette shows each
command's key and what it does, and keeps commands that can't run right now in the list, dimmed, with
the reason. On first launch you choose a keymap: Emacs, CUA, Sublime Text, VS Code or IntelliJ IDEA,
plus an optional Vim mode.

![The command palette after typing fold: each matching command with its Emacs key, and what the selected one does](https://www.adeleon.dev/media/editora/command-palette.png)

### Language servers and a debugger

Nearly 30 language servers, detected on your `PATH` or installed from Settings, for diagnostics, go-to, rename,
code actions and inlay hints. Step debugging for about 20 languages over DAP, including Java, Kotlin, Python,
JS/TS, Go, Rust, C/C++, C# and Ruby.

![A Go program in the debugger: inline values beside each line, and the Debug window with call stack, variables and console](https://www.adeleon.dev/media/editora/debugger.png)

### Diff and merge

Side by side or unified, with word-level highlights. Compare against HEAD, a branch, a tag, another
file or a whole folder; resolve conflicts in a three-way merge view. `editora --diff-ui LEFT RIGHT` opens
just the diff window.

### Local History

A snapshot on every save, and before anything else overwrites or deletes the file: a reload from disk,
Replace in Files, a Git discard, the AI agent. Diff any snapshot against the current file and restore
it. Unsaved edits also survive a crash.

![Local History: a file's revisions with the reason for each, and the selected one diffed against the current text](https://www.adeleon.dev/media/editora/local-history.png)

### The Doctor

Editora leans on outside tools: language servers, debuggers, `git`, build tools. The Doctor is a
full-tab report on every one of them: whether each is installed, which version, which copy it found, and an **Install…**,
**Turn On** or **Settings…** button on the rows that need one. It's the place to start when a
language server or debugger won't.

![The Doctor tab: the Build Tools section with each tool and its path, five not installed, AI and Agents turned off with Turn On, and the other sections folded to one OK line each](https://www.adeleon.dev/media/editora/doctor.png)

### An MCP server for your agent (beta)

Turn it on and Claude Code, or any [MCP](https://modelcontextprotocol.io) client, can read the editor's
state: open buffers (unsaved text included), diagnostics, Git status, test results, the debugger's state. It
can edit files and run palette commands. By default every edit it makes shows up as a proposal with a
diff for you to accept or reject. It's off by default, loopback-only and token-protected. Editora asks before an agent runs a command, with Don't Run
as the default button, and an agent can't trust a folder, turn on plugins or change what it's allowed to
do. I use it while building Editora itself.

### Markdown preview, math included

Split or full preview with GitHub styling. Inline `$…$`, display `$$…$$` and `math` fences render as
typeset math, while prices like $5 and shell variables like `$HOME` are left alone. Mermaid fences render
as diagrams, both panes scroll together, and you can export to PDF, HTML, Word or OpenDocument.

![A Markdown file in Split mode: LaTeX source on the left, the rendered integral, sum and aligned equations on the right](https://www.adeleon.dev/media/editora/markdown-math.png)

### Also in the box

- **Git and GitHub** through your own `git` and `gh`: gutter hunks, commit window, log graph, blame,
  worktrees, pull requests and CI runs
- **Previews**: Markdown, Mermaid, PlantUML, Typst, data-file trees, OpenAPI, and plain-English readings
  of crontab, systemd and GitHub Actions files
- **Tooling**: Maven, Gradle, npm, Cargo and Go tasks, an HTTP client, a log viewer, SFTP remote files
- **Plugins** from a signed registry, and an AI agent panel over the Agent Client Protocol
- **About 30 themes**, Zen mode, settings sync through a Git repo you own, and a UI in eight languages (Dutch and Polish are new and still need a native speaker's review)

The full tour is on the [features page](https://editora-project.dev/#features) and the
[screenshots](https://editora-project.dev/screenshots/).

## How it's built: mostly by Claude Code

The main source tree is roughly 700k lines of Java, plus about 3,000 test files. Nobody can hold
that much in their head, me included, so a lot of the work goes into documentation and automated checks.
When I see the same mistake twice, I add a rule for it.

### Is this vibe coding?

"Vibe coding" usually means prompting until something runs, accepting whatever comes back, and not
reading the code. Even with Claude writing most of the lines, Editora is built the other way:

- I decide what gets built and how it's structured. The big calls, like forking RichTextFX, running
  Git through its command line and keeping plugins out of their own module layer, are written up as
  decision records, and the agent works inside them.
- The rules the project runs on are mine, and most were added after something went wrong: a
  regression test for every fix, no change that makes the editor slower, every flaky test fixed at its
  cause, and plugins that keep working across releases.
- Every change arrives as a pull request with its tests, and CI runs on it before it merges.
- I review the code. The risk check points me at the changes to read before they merge, and the
  subsystem reviews go deep on one area at a time. Those reviews find real bugs, and the fixes go
  through the same process.
- Before a release, I compare its speed with the previous release's.

### Written-down context

An agent starts every session knowing nothing about the codebase, so the repository has to explain
itself:

- [`AGENTS.md`](https://github.com/adriandeleon/Editora/blob/master/AGENTS.md) is the agent's entry
  point: the commands, a change checklist, how pull requests work, and a map of the docs.
- [`docs/`](https://github.com/adriandeleon/Editora/tree/master/docs) holds the architecture overview,
  conventions, a list of gotchas, the performance and testing guides, a couple dozen subsystem write-ups (LSP and DAP,
  the Project Map, the terminal, crash recovery, …) and about 20 decision records explaining *why* things are
  the way they are: why settings are JSON, why remote work runs over plain SSH, why AI keys live in the
  OS keychain.
- The agent keeps these docs current as part of each change, and the user guide lives in the same repo,
  so a change that affects what users see updates its page in the same pull request.

### Guardrails in the build and CI

Sooner or later an agent skips a rule that exists only in a Markdown file, so the rules I care about
are also checks that fail. Some are old, and some I added only this past week; the new
ones are marked.

- Null safety and common bug patterns are compile errors. Every package is `@NullMarked` and checked by
  NullAway in JSpecify mode, with no suppressions in main code, plus Error Prone at error level with a couple dozen of
  its bug-class warnings promoted (non-atomic volatile updates, locale-dependent case folding,
  collections modified while iterated, …).
- Dozens of guard test classes fail the build when, say, the editor core
  depends on the UI package, a source file passes the size cap, a test uses `Thread.sleep` instead of
  waiting for the thing it's waiting on, or a UI string is missing from one of the eight languages.
- Every bug fix needs a regression test, and *(new)* a CI job runs that test against the code from
  before the fix, failing if it passes there too.
- JaCoCo holds the build to around 90% line and method coverage and close to 80% branch coverage.
  *(New)* Every night, PIT mutation testing runs on the packages where a bug would lose or corrupt
  text, and fails if the tests catch fewer mutants than last time's floor. When a package does better, its floor is raised.
- Changes on hot paths are A/B-measured against `master` before
  the pull request opens, a frame-budget test in CI fails on extra frames, allocations or leaks, a nightly
  perf run watches the trend, and each release is compared with the previous tag. A real slowdown
  gets fixed or explained before the release.
- A flaky test gets its root cause fixed instead of a rerun or a longer timeout, because a suite that
  fails at random teaches people (and agents) to ignore red builds.
- *(New)* Pull requests get an automated Claude review in a fresh context: the repository, `AGENTS.md` and
  the diff, without the reasoning of the session that wrote it. Its comments are advisory and don't
  block a merge.
- A pull request that touches saving, settings migrations, secrets,
  folder trust, remote logins, agent access, the plugin API or releases, or a very large change to
  production code, gets a Risk review check *(new)* that stays red until I've reviewed it and labeled it.
- Editora works toward a numbered edition of
  [Pauta](https://pauta-project.dev/), the guidelines I write for my desktop apps: keyboard access,
  window behavior, accessibility, packaging. For a user that means the same keys and window behavior
  across my apps. The agent reads the rules for a page
  before building a feature there. Every rule the app misses is an entry in a `pauta.json` file with an
  issue, and a test keeps that file, the README and `AGENTS.md` in step with the edition. The
  conformance level shown in the app is computed from that file.

The new checks are still being tested:
today only the build and the formatting check block a merge, and the regression-test job and the risk
check will become required checks once they've proven reliable.

### What hasn't worked as well

Classes keep growing. Left alone, an agent adds the next method to whichever file already
knows the most, and you end up with controllers thousands of lines long. There's a size cap enforced by a test, and
I've done split passes on the biggest offenders, but a couple dozen files are still over 3,000 lines.

Reviews take real time. The subsystem reviews (the debugger, the plugin system, the MCP server,
Git) keep finding real problems: dozens of findings per
review, usually including a couple of serious ones. Checking the code still takes far longer than
producing it.

## Try it

Grab a package from [GitHub Releases](https://github.com/adriandeleon/Editora/releases/latest) or the
[download button](https://editora-project.dev/#download). The `.dmg`, `.deb`, `.rpm` and `.msi` packages
bundle their own Java runtime, so there's no JDK to download or install first:

- **macOS**: signed and notarized `.dmg` (Apple Silicon or Intel), or
  `brew install --cask adriandeleon/tap/editora` on Apple Silicon
- **Linux**: `.deb`, `.rpm`, AppImage or tarball on x64, and a tarball on arm64; there's an apt
  repository too
- **Windows**: `.msi` (not code-signed yet, so SmartScreen will complain on first launch; signing is in
  progress)
- **Linux or Windows with JDK 25**: a fat jar, `java -jar`

Or build it:

```bash
git clone https://github.com/adriandeleon/Editora.git
cd Editora
./mvnw javafx:run
```

The update check is opt-in (it asks on first launch), and the
[FAQ](https://editora-project.dev/docs/faq/) lists everything else Editora can send over the network.

I'd love feedback, especially from people who live in Emacs, IntelliJ or VS Code: what would stop you
from switching? Issues and stars are welcome at
[github.com/adriandeleon/Editora](https://github.com/adriandeleon/Editora).

## Links

{% github adriandeleon/Editora %}

- Home page: [editora-project.dev](https://editora-project.dev), with downloads, the user guide, every command and keybinding, and the news
- Source: [github.com/adriandeleon/Editora](https://github.com/adriandeleon/Editora)
- Pauta: [pauta-project.dev](https://pauta-project.dev), the guidelines Editora and my other JavaFX apps follow
- Vitrina: [vitrina-project.dev](https://vitrina-project.dev), the apt repository for Editora and my other apps
- Me: [adeleon.dev](https://www.adeleon.dev)
