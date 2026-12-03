<p align="center">
  <img src="assets/banner.svg" alt="Easy Peasy — small edits, no ceremony" width="760">
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-F2B705?style=flat-square&labelColor=3D2E00"></a>
  <a href="https://www.skills.sh/pc33x/easy-peasy/easy-peasy"><img alt="Install easy-peasy" src="https://img.shields.io/badge/install-easy--peasy-F2B705?style=flat-square&labelColor=3D2E00"></a>
</p>

<h3 align="center">Tired of an agent running the whole test suite for a one-line UI change?</h3>

Fix a typo, adjust a button label, tweak a constant, or clean up a small AI-generated rough edge — without turning it into a full-project task. Easy Peasy helps the agent **find the right source** and **make the smallest change**. That's it.

<p align="center">
  <img src="assets/tradeoff.svg" alt="The trade-off: Easy Peasy skips builds, tests, and linters. Use it when the change is clear and local, not when you need a bug investigation or a risky change verified." width="760">
</p>

---

## Quick start

**1. Install** with the skills CLI <a href="https://skills.sh/"><img alt="skills.sh" src="https://img.shields.io/badge/skills.sh-F2B705?style=flat-square" align="absmiddle"></a>

```bash
npx skills add Pc33x/easy-peasy
```

Add **-g** to install globally instead of in the current project.

**2. Run /easy-peasy** followed by a specific instruction:

<img src="assets/run.svg" alt='/easy-peasy Change the "Submit" label to "Save changes" on the profile form' width="760">

Tip: include a file path, function name, or exact text when you know it. Easy Peasy never starts on its own — you invoke it.

---

## At a glance

| | Full workflow | Easy Peasy |
|:--|:--|:--|
| **Best for** | Investigations, broad or risky changes | Small, well-defined edits |
| **Approach** | Explore, change, run checks | Locate source, minimal edit, skip checks |
| **Trade-off** | Slower, more verification | Faster, less verification |

## What to expect

In my tests on medium and large codebases, Easy Peasy used about **half the tokens** and took about **half the time** of a normal prompt with a full workflow.

<p align="center">
  <img src="assets/comparison-bars.svg" alt="Bar chart: normal prompt 100%, Easy Peasy 50% for both token use and time." width="760">
</p>

<sub>Observed results, not a formal benchmark or a guarantee. Actual numbers depend on your prompt, task, codebase, model, and situation.</sub>

---

## When to use it

| Great fit | Use a full workflow instead |
|:--|:--|
| Change a button label or other UI text | Investigate a bug or an intermittent failure |
| Update a constant or a simple condition | Rename something across the codebase |
| Make a local change to one function | Change an API, schema, or dependency |
| Fix a typo or polish a small AI-generated rough edge | Broad refactors or anything that needs tests to prove it's correct |

If a request is unclear, has several plausible targets, or turns out bigger than a local edit, Easy Peasy **stops and asks** (at most three questions) instead of guessing, and suggests a full workflow when needed.

## Examples

<img src="assets/examples-good.svg" alt="Good fits: change a profile form label, allow three retries in canRetry, set the session timeout in config/auth.ts to 30 minutes." width="760">

<img src="assets/examples-bad.svg" alt="Better handled by a full workflow: investigate checkout failures, rename UserId to AccountId everywhere, upgrade React to version 19." width="760">

### What a session looks like

If a label appears in several places, Easy Peasy asks you to choose instead of picking one at random:

<img src="assets/session.svg" alt="Example session: Easy Peasy finds 3 possible locations for the Submit label, asks which one, then changes only the chosen one and lists what was not verified." width="760">

---

## License

MIT — see the LICENSE file. <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-F2B705?style=flat-square&labelColor=3D2E00" align="absmiddle"></a>
