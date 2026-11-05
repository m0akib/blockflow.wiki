# BlockFlow internals wiki

BlockFlow is a browser extension (Chrome, Firefox, Safari) for building automations out of connectable
blocks, n8n style, written with WXT + React + TypeScript + React Flow. This wiki is the **internals
reference**: what every module does, how the pieces talk to each other, and how to change them safely.

**Source:** this wiki lives in the repo at [docs/wiki](https://github.com/akibh-dev/blockflow/tree/main/docs/wiki) and is published to the Forgejo and GitHub wikis
with `npm run wiki:publish`. Edit the files in the repo, never the web wiki pages (the next publish
overwrites them).

## Which document do I want?

| You want to… | Read |
| --- | --- |
| Use BlockFlow or have an AI build workflows | [Usage guide](https://github.com/akibh-dev/blockflow/blob/main/docs/guide/README.md) and the generated [block reference](https://github.com/akibh-dev/blockflow/blob/main/docs/guide/blocks.md) |
| Understand the design and why it is shaped this way | [Architecture](https://github.com/akibh-dev/blockflow/blob/main/docs/ARCHITECTURE.md) |
| Learn to write extensions by hand, starting from plain JS | [Learning course](https://github.com/akibh-dev/blockflow/blob/main/docs/learning/README.md) |
| Find out what a module does, or change it | This wiki |
| Send a change | [Contributing](https://github.com/akibh-dev/blockflow/blob/main/CONTRIBUTING.md) |

## The big picture

```text
 Editor (React, src/entrypoints/editor)      Background worker (src/entrypoints/background.ts)        Web pages
 ─────────────────────────────────────       ──────────────────────────────────────────────────        ─────────
 edit workflows ───────▶ storage ──────────▶ diff workflows, start/stop triggers
 Run / Stop / Pick ────▶ messages ─────────▶ WorkflowRunner (src/core) ──▶ Host (src/browser) ──▶ page agent (src/dom)
 run log, reports ◀───── storage ◀────────── runs, logs, datasets          alarms, tabs, CDP, offscreen
```

- **`src/core`**: the engine and all blocks. No browser APIs; everything external goes through the `Host`
  interface, so it runs in plain Node tests.
- **`src/browser`**: the real `Host`: tabs, scripting, alarms, storage, CDP, popups, downloads.
- **`src/dom`**: code injected into web pages: the page agent, locators, picker and recorder.
- **`src/entrypoints`**: the extension's entry points: background worker, editor page, content scripts,
  offscreen document.
- **`src/shared`**: message types and storage keys shared by the worker and the editor.

## Pages

**Engine (`src/core`)**
- [Core Engine](Core-Engine): runner, runs, ports, sessions, the `Host` interface and the block contract
- [Core Modules](Core-Modules): expressions, templates, conditions, CSV, reports, schedules, URL patterns, Playwright export…
- [Page Protocol](Page-Protocol): every page request a block can send to a tab
- [Block Internals](Block-Internals): how blocks are built, with a table of all of them
- [Adding a Block](Adding-a-Block): step by step, with a checklist

**Browser side (`src/browser`, `src/shared`)**
- [Background Worker](Background-Worker): start-up, listeners, the offscreen document
- [Browser Host](Browser-Host): every `src/browser` module and browser differences
- [Scheduling and Timers](Scheduling-and-Timers): alarms, the hybrid scheduler, the 30-second rule
- [Message Protocol](Message-Protocol): every runtime message
- [Storage Keys](Storage-Keys): everything kept in extension storage

**In the page (`src/dom`)**
- [Page Agent](Page-Agent): how page ops are carried out inside tabs and frames
- [Locators](Locators): locator syntax, resolution and generated locators
- [Picker and Recorder](Picker-and-Recorder): element picking and recording actions as blocks

**Editor (`src/entrypoints/editor`)**
- [Editor](Editor): structure, state, storage and the workflow ↔ canvas conversion
- [Editor Components](Editor-Components): one section per component

**Project**
- [Testing](Testing): unit, DOM and end-to-end tests, and the fake host
- [Build and Release](Build-and-Release): npm scripts, manifest, permissions, per-browser builds
- [Tooling and Scripts](Tooling-and-Scripts): generated docs, example sync, wiki publishing, CI

## Rules worth knowing before you touch anything

These come from [CLAUDE.md](https://github.com/akibh-dev/blockflow/blob/main/CLAUDE.md), which has the full list:

- `src/core` never imports browser APIs or DOM types. It reaches the outside only through `Host`.
- Blocks never use `setTimeout` for workflow timing, because the MV3 worker sleeps. Use `ctx.timers` and `ctx.state`.
- Payloads stay JSON-serialisable.
- Use relative imports only, and `import type` for types.
- After changing blocks, run `npm run guide:sync`. After changing a lesson, run `npm run learn:sync`. `npm run check` must pass.
