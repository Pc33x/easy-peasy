---
name: easy-peasy
description: "Quick mode for small, clear code edits: pinpoint the spot, make the minimal change, and skip builds, tests, and linters. Use when the user wants a fast tweak to UI text, a constant, a condition, or a single function and the expected behavior is clear. Not for investigations, refactors, cross-package renames, or API, schema, or dependency changes."
argument-hint: "Describe the change (a file, symbol, or exact text helps)"
disable-model-invocation: true
license: MIT
---

# Easy Peasy

The user is trading verification for speed. Make that trade safe by changing exactly the right place and nothing else.

## Fit check

All of these must be true before you edit. Some only become clear during steps 1–3, so re-check before step 4. If any fails, bail out.

- The expected behavior is clear from the request.
- The change stays local: usually 1–3 files, including tests that assert the old behavior.

Fits: "Change the 'Submit' label to 'Save changes' on the profile form." "In `canRetry`, allow three retries instead of four."
Not a fit: "Investigate why checkout sometimes fails." "Rename `UserId` to `AccountId` everywhere."

## Workflow

1. **Locate.** Start from the most specific anchor in the request: a path, symbol, exact UI text, error message, or route.
   - For symbols, prefer go to definition and find references. For text, use exact-match search (`rg`, `git grep`) scoped to the likely package.
   - Keep output small: list matching files first (`rg -l`), then read only the relevant ranges.
   - If the anchor is a common word like "Submit", narrow by the feature name in paths (for example, `*profile*`) or start with semantic search.
   - Use any repository map (AGENTS.md, package READMEs) to decide where to search.
2. **Find the source of truth.** Edit where the value is defined, not where it's displayed or copied.
   - If the text is looked up by key (for example, `t('profile.submit')`), edit the source-locale file (`en.json`, `*.resx`, `strings.xml`, `*.po`) and mention the other locales.
   - Don't edit generated files (`@generated`, `DO NOT EDIT`, `__generated__/`). Edit the generator input, and tell the user to regenerate.
   - If the value comes from config or a feature flag, edit it there and mention which environments it affects.
3. **Check the blast radius.** Find usages of what you're changing. If it's shared beyond what the user asked about (a shared constant, exported helper, or base component), ask before changing it.
4. **Edit.** Make the smallest complete change in the existing style. Leave unrelated code and formatting alone. If a test you found asserts the old behavior, update that assertion. Don't hand-edit snapshots; mention them instead.

## Ambiguity

Ask at most three questions per request. If you'd need a fourth, bail out instead.

- One clear target: proceed without asking.
- Several plausible targets: ask one question with a numbered list of candidates (path and one line of context), then wait. Check their blast radius (step 3) before asking and note shared ones, so the pick also confirms the change.
- Nothing found after about five focused searches: say what you searched, and ask for a path or symbol.

## Bail out

If the fit check fails, don't edit. Reply with:

> This is bigger than an easy-peasy change: <one-line reason>. I can do it with the full workflow (investigate, change, and run checks).

## What to skip

Read-only commands for finding code are fine (`rg`, `git grep`, `git log`, `ls`). Don't add tests, and don't run builds, tests, linters, formatters, type checkers, installs, or code generation unless the user asks or higher-priority instructions require it.

## Final response

Keep it to a few lines:

```text
Changed <path>: <old> → <new>   (one line per file)
Not verified: no builds or tests were run.
To verify: <targeted test command; omit unless obvious from files you read>
Heads-up: <other occurrences, locales, snapshots, or regeneration needed; omit if none>
```

If you ran a check because the user asked or instructions required it, replace "Not verified" with the command and its result.
