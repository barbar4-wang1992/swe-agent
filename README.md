<h1 align="center">Swe Agent - Issue to Pull Request Coding Agent for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0891b2?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Swe Agent - coding agent, GitHub issues, automated pull requests, test runs</i></p>

<p align="center"><img src="./assets/cover.png" alt="Swe Agent on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 Click to Install</h2>

<p align="center">
  <a href="https://barbar4-wang1992.github.io/swe-agent/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A contract developer maintaining several small open source Python projects, using Swe Agent for about eight months. Most work is fixing reported bugs and small enhancements straight from GitHub issues, often in repos they only touch once a month.

## Opening question

> Q: What does a normal day with Swe Agent actually look like?

Most mornings start with a queue of triaged issues. The user points Swe Agent at one issue, lets it read the repo and the failing test, then reviews the diff it proposes. The built-in test runner output is the first thing they check, before reading a single line of the patch.

## On the workflow

> Q: How do you start a new task in Swe Agent?

The user copies the issue URL and runs `swe run <issue-url>` from the terminal in the repo root. Swe Agent clones a working branch, indexes the codebase, and drafts a plan. They usually edit that plan before letting it write code, which cuts down on wrong turns.

> Q: What happens in the middle of a session when things go sideways?

When tests fail midway, the user opens the test log panel and reads the last failing assertion. Then they add a short hint to the task prompt, something like "the parser expects bytes, not str", and resume. Swe Agent reruns only the affected test file instead of the whole suite.

> Q: How do you finish and deliver the work?

Once tests pass, the user reviews the diff in the review pane, stages or reverts individual hunks, and runs `swe pr open` to push the branch and draft the pull request. The PR description is pre-filled from the issue and the plan, and they trim it before submitting.

## Hot takes

| Topic | Hot take |
|---|---|
| Autonomy | overrated, keep a human on the plan |
| Test runs | worth learning early |
| Prompt hints | best kept short |
| Branch naming | best kept at defaults |
| Diff review | never skip it |

## Closing question

> Q: What would you tell someone starting with Swe Agent today?
​
Set the max iteration limit low on day one, around ten, and raise it only when a task genuinely needs more. It forces you to write clearer issue scopes and keeps runaway sessions from burning time on a vague bug report.

## Notes

Swe Agent is a third-party tool. GitHub is a trademark of GitHub, Inc. Windows is a trademark of Microsoft Corporation. The interviewer is a fictional composite of practitioner experience, and opinions expressed are illustrative only.

<!-- m:77d521986e -->

