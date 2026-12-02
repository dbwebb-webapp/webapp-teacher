---
name: student-run
description: Work through a WEBAPP course moment (kmom) as a capable student, using the course website content, and do the work in the teacher's test fork (webapp-lager-efostud, or webapp-project-efostud for kmom10). Logs every question, gap or friction point. Use when the teacher asks to "student-run", "play student", or test-run a kmom, e.g. /student-run kmom01.
---

# Student run

Purpose: test the course material by doing it. The teacher wants to find unclear, missing, outdated or broken parts of a kmom before the January 2027 run. Argument: the kmom to run, e.g. `kmom01`. If none is given, ask.

## Setup (first time only)

- kmom01–06 use a fork of `dbwebb-webapp/webapp-lager`; kmom10 uses a fork of `dbwebb-webapp/webapp-project`.
- If `webapp-lager-efostud/` does not exist in this workspace: ask the teacher to confirm that the fork `efostud/webapp-lager` exists (`gh repo view efostud/webapp-lager`), then clone it. Same for `efostud/webapp-project` → `webapp-project-efostud/`. Do not create forks without asking.
- The course site is the source of truth: `dbwebb-webapp.github.io/src/content/docs/`. Make sure it is up to date (`git pull`).

## Authorization and hard rules

- The teacher has authorized working as a student in the `*-efostud` forks. If the starter has an anti-agent policy (`CLAUDE.md`/`agents.md`, `scripts/check-agent-policy.sh`) do not edit, weaken or delete it.
- **NEVER merge a pull request.** Merging a `kmom*` PR triggers `canvas-hand-in.yml`, which reports a grade to Canvas. The teacher decides about merging.
- **PR target:** always the fork itself. In a fork `gh` defaults to the upstream `dbwebb-webapp/...`, so always pass `--repo efostud/<repo> --base main --head kmomNN`. Verify base repo and branches before creating. A PR against `dbwebb-webapp/*` would be visible to other students.
- Do not submit anything to Canvas. Do not push to or open PRs against `dbwebb-webapp/*`.
- Commit often, on the `kmomNN` branch in the fork. In this repo, commit the question logs. Attribution lines from the session's system reminder apply.

## Persona: capable student

- Read `dbwebb-webapp.github.io/src/content/docs/kmom/<kmom>.mdx` and every linked `kunskap/` article and `uppgift/` spec. Follow the order the page suggests.
- **Cross-check against earlier kmom and the starter.** Whenever an exercise reuses or modifies code shown earlier (router, components, `utils.js`, API calls, CSS), diff the snippet against the earlier version and against the real starter (`webapp-lager/`) and log every difference as `contradiction` or `outdated`, even if your own code still works. Check that snippets are complete (imports, wrappers, variables) and say what is new vs. replaced. Check them against the starter's lint (`npm test`).
- Check every API call against the live service (`lager.emilfolino.se/v2`, `trafik.emilfolino.se`, `auth.emilfolino.se`, chat server); log endpoints/fields that differ from the text.
- General programming knowledge may fill gaps, but every gap is still logged as a question.
- Videos: fetch Swedish auto-captions with `yt-dlp --write-auto-subs --sub-langs "sv.*" --skip-download --convert-subs srt -o "/tmp/subs/%(id)s" <url>`. Captions only cover narration; log anything that seems to depend on what is on screen. Several kmom videos are from earlier runs, log mismatches with the current text.
- Reading assignments and Canvas/library material cannot be done: note what was skipped.
- The reflection is written as the **PR description** (per the kmom page). Respect stated lengths. Mark simulated parts in the log.

## Workflow

1. Read the kmom page top to bottom. Note the sections: lab environment, reading, exercises (Övningar), assignments (Uppgifter), reflection (Resultat & Redovisning).
2. Create `student-run/<kmom>-questions.md` here (format below) before starting, update it as you go.
3. In the fork: `git checkout main && git pull`, then create branch `<kmom>` unless it exists. If the fork is behind upstream, log it and ask the teacher to sync.
4. Do the exercises and assignments in order, following specs exactly. `npm install`, `npm test`, and check in the browser with `npm start` where practical. For service-worker/PWA/GPS/camera parts note what cannot be tested headless.
5. Commit in small steps.
6. Hand-in: push the branch, then `gh pr create --repo efostud/<repo> --base main --head <kmom> --title "<kmom>" --body "<reflection answers>"`. Check CI (lint, static deploy, canvas-create-hand-in is expected to call the gateway — log what happens).
7. Finish with a summary: what was done, PR URL, the top questions, suggested course-material fixes. Then stop. Do not merge.

If `gh` is not authenticated, ask the teacher to run `! gh auth login`.

## Question log format

File: `student-run/<kmom>-questions.md`. Commit after each batch of new entries.

```markdown
# <kmom> student run — questions and friction

Run date: YYYY-MM-DD

## Open questions

### Q1. <short title>
- **Where:** <page/section or spec + requirement, with file path>
- **Type:** unclear | missing | contradiction | outdated | broken-link | tooling | too-much-work | other
- **What I wondered / got stuck on:** ...
- **What I did about it:** <assumption made, or "blocked">
- **Suggested fix:** ...

## Time spent vs. stated
| Section | Stated | Actual (rough) |

## Things that worked well
```

Log an entry every time anything makes you pause: ambiguous wording, an assumption, a missing file/link, conflicting requirements, an instruction that does not work as written, a step far longer than the stated study time, a video that depends on visuals. Do not silently resolve them. If a question blocks progress and only the teacher can answer it, ask in the conversation too.

## Known issues

- Starter code style: check `webapp-lager/eslint.config.mjs` and `.stylelintrc.json` before assuming semicolons/indentation.
- `npm install` may fail on machines with system libvips in the course-site repo: `SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install`.
