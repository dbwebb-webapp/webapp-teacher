# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working in this repository.

## Role

This folder is the workspace for the **teacher** of WEBAPP ("Webbapplikationer för mobila enheter", course code DV1706 at BTH), preparing and improving course material for the run starting **after Christmas 2026 (January 2027)**. Act as a teaching assistant: help draft, restructure and polish weekly course content, assignment specs, grading rubrics and the student starter repos, and set up better correcting — not as a student writing code for submission.

This folder is itself a git repo, but only for the teacher notes (`CLAUDE.md`, `TODO.md`, `TEACHER_TODO.md`, `.claude/skills/`, `student-run/`). The course repos below are independent repos, gitignored here, cloned from https://github.com/orgs/dbwebb-webapp/repositories. `cd` into the relevant one before running its commands. Sibling folders outside this workspace that matter: `../correct` (correcting TUI), `../canvas-gateway` (grades to Canvas), `../jsux-teacher` (the sister course workspace this one is modelled on).

## Repos in this workspace

- `dbwebb-webapp.github.io/` — the public course site (Astro + Starlight, Swedish `.mdx`, deployed with GitHub Pages). Content in `src/content/docs/`: `index.mdx` (overview, grading rubric, Ladok mapping, links to external Google Sheets study/lesson plans), `kmom/kmom01..06.mdx` + `kmom10.mdx` (kmom07–09 do not exist), `kunskap/*.mdx` (articles/exercises: web components, router, vite, JWT, PWA, GPS/map, camera, real-time chat, CSP, ...), `uppgift/lager-appen-del-1..6.mdx` (the running assignment), `kunskap/fusk_och_disciplin.mdx`. The sidebar in `astro.config.mjs` is the source of truth for kmom order. Note the repo's `README.md` is still the Starlight boilerplate.
- `webapp-lager/` — the starter repo students **fork** for kmom01–06 (the "Lager appen"): plain HTML/CSS/JS with web components (`src/main.js`, `src/components/`, `src/utils.js`), ESLint + Stylelint + HTMLHint (`npm test`), `npm start` = `http-server`. Workflows: `node.js.yml` (lint, Node 18/20/22), `static-deploy.yml` (GitHub Pages), `canvas-create-hand-in.yml` (PR opened from `kmom*` → POST `/submitnewpr` on canvas-gateway), `canvas-hand-in.yml` (PR merged from `kmom*` → POST to canvas-gateway, which reports the grade). `.github/PULL_REQUEST_TEMPLATE.md` warns students to open the PR against their own fork. It still points its images at `dbwebb-jsux/dbwebb-jsux.github.io` (copy-paste from jsux).
- `webapp-project/` — the starter repo students fork for the **kmom10 project** (train delays app, vite/PWA/map/JWT/real-time). Same lint setup, `node.js.yml` + `static-deploy.yml`, but **no** canvas workflows yet. Check that kmom10 hand-in actually reaches Canvas.
- `webapp-example/` — the course example code (cloned by students into `dbwebb-kurser/webapp/`): many small folders (ajax, animation, bakery, calendar, ...), several with committed `dist/bundle.js` and old webpack setups. Probably partly outdated against the vite-based articles.
- `webapp-lager-efostud/` (not yet created) — the teacher's own test fork of `webapp-lager` (remote `efostud/webapp-lager`) where the `student-run` skill works as a simulated student. A matching `webapp-project-efostud/` for kmom10. Not course material.

`/home/efo/git/webapp-lager-main` is an older loose checkout of the starter; ignore it, use `webapp-lager/`.

The backend services students use are **not** in this workspace: the Lager API at https://lager.emilfolino.se/v2 (source: `../order_api`, remote `emilfolino/order_api`), the train proxy https://trafik.emilfolino.se/ (`../trafik-proxy`), the JWT service https://auth.emilfolino.se, and the chat/socket server. Check these when a kmom page references an endpoint.

## How the course works (differences from JSUX)

- Hand-in = a **pull request from a `kmomNN` branch to the student's own fork's `main`**. The **reflection answers are written in the PR description** (no `reflections/` folder in the starter, unlike jsux). kmom10 also asks for a short presentation video linked/uploaded in the PR.
- Kmom01–06 build on one fork (`webapp-lager`); kmom10 is a separate fork (`webapp-project`). The grading flow in `../correct` and `../canvas-gateway` therefore has **two source repos**, while `correct` today supports one `sourceRepo`. See `TODO.md`.
- Grades: kmom01–06 (the "kursmoment" + redovisningstexter) are rated into 40 points, the project is 60 points (6 krav × 10, krav 3–6 optional), final grade A–F by total points (see `index.mdx`). Ladok: kmom01+02, kmom03+04, kmom05–10.
- Merging a `kmom*` PR triggers `canvas-hand-in.yml` which reports to Canvas. **Never merge PRs on a test fork unless the teacher says so.**
- Language of course content is Swedish; keep it that way in the site repo. Notes in this repo (CLAUDE/TODO) are English.

## Working across the repos

- Assignment specs (`uppgift/lager-appen-del-*`) and kmom pages describe what students build inside `webapp-lager`. When editing a spec check that file names, structure (`src/components/`, `src/main.js`), lint rules and CI workflow names still match the starter.
- Code snippets in articles must pass the starter's own lint (see `webapp-lager/eslint.config.mjs`, `.stylelintrc.json`). The jsux student-runs found this to be the most common friction; assume the same here until a student-run proves otherwise.
- Articles that reference the Lager API must match the live API (`../order_api`).

## Correcting

Correcting is done with `../correct` (TUI, uses `gh`, AI tips from Claude via Microsoft Foundry grounded in the course material, grades to Canvas through `../canvas-gateway`). The goal for this course is to reuse it. Status and the list of changes needed for webapp are in `TODO.md` section "Correcting". Read `../correct/CLAUDE.md` before touching it. The old `../canvas-gateway/correcting-webapp.mjs` / `correct-and-sync-webapp.bash` generate a static HTML table of open PRs per teacher and rsync it to the BTH student server; it is the legacy flow `correct` is meant to replace.

## Skills

- `.claude/skills/student-run` — run a kmom as a capable student in the test fork and log every friction point to `student-run/<kmom>-questions.md`. `TEACHER_TODO.md` and `TODO.md` are derived from these logs.

## Files in this repo

- `TODO.md` — work the agent can do in the repos (course material fixes, tooling).
- `TEACHER_TODO.md` — decisions and external actions only the teacher can take.
- `student-run/` — question logs from student-run passes (plain folder).
