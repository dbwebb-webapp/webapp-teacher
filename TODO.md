# TODO — WEBAPP course, run January 2027

Agent-doable work. Items needing a decision or an external action by the teacher are in `TEACHER_TODO.md`.
This list is a first pass from reading the repos (2026-12-02), **not yet confirmed by a student-run**. No course
evaluation for webapp has been read yet; add its items when available (see TEACHER_TODO). Also take over the
open items in `../jsux-teacher/TODO.md` that apply here (setup text instead of video, definition of done,
lint-clean snippets, fork update section, ...).

## 1. Housekeeping found while reading the repos

1. **Course site `README.md` is the Starlight boilerplate.** Replace with a real description (structure, `npm run dev`, deploy, how to add a kmom).
2. **`webapp-lager/.github/PULL_REQUEST_TEMPLATE.md` images point at `dbwebb-jsux/dbwebb-jsux.github.io`.** Move `correct.png`/`wrong.png` into `dbwebb-webapp.github.io/src/assets` (or `public/`) and fix the URLs, otherwise the warning shows broken images if that repo changes.
3. **`webapp-lager/package.json` `test` script is `echo "Implement later"`** and only `posttest` lints. Decide what `npm test` should be (see section 3).
4. **`webapp-project` has no Canvas workflows.** `canvas-create-hand-in.yml` / `canvas-hand-in.yml` exist only in `webapp-lager`. Add them (course `webapp`) so kmom10 is reported, unless kmom10 is handed in some other way (TEACHER_TODO).
5. **Node matrix 18.x** in `node.js.yml` is EOL; check `package.json` engines and drop 18, add 24 if the tooling supports it.
6. **`webapp-example`** contains old webpack-based examples with committed `dist/bundle.js`. Check which examples the articles still reference, mark/remove the rest, add a README index.
7. **Course site content has revision headers from 2018/2023** (e.g. `lager-appen-del-1.mdx`, "Första utgåvan ... webapp v3"). Update dates when text changes; fix the wrong "v3"/"v5" history.
8. **`kmom01.mdx` and others still contain "Veckans genomgång/föreläsning" video embeds with dates from older runs** and the hand-in/setup videos. Compare with jsux T26 and T5: replace mechanical setup videos (fork, SAML, Canvas) with step-by-step text, remove outdated lecture embeds (teacher decides which, see TEACHER_TODO).
9. **Course code**: `index.mdx` says DV1706 in the kursplan text; check the Canvas/Ladok text is consistent with the 2027 course instance.
10. **Check Canvas course links** (e.g. the `bth.instructure.com/courses/6949/...` assignment link in kmom01) point at the 2027 course instance.

## 2. Material consistency (do before the first student-run)

11. **Run `npm run build` in the course site** and fix broken links/images.
12. **Run `npm install && npm test` in `webapp-lager` and `webapp-project`** and fix failures (stylelint/eslint config versions, Node versions).
13. **Verify every external endpoint** named in articles/specs: Lager API v2 docs, `trafik.emilfolino.se` (`/stations`, `/delayed`, `/messages`, `/codes`, live positions), `auth.emilfolino.se`, the chat server in `real-tids-chatt.mdx`. Fix text that no longer matches the services.
14. **Cross-check code snippets in `kunskap/*.mdx` against `webapp-lager/src`** (web-components, router, forms, tables, JWT, camera, GPS, chat, PWA, vite). Make them lint-clean and explicit about add vs. replace.
15. **Add a "definition of done" checklist** to each `uppgift/lager-appen-del-*.mdx` and each kmom 10 krav (files expected, what to see in the browser).
16. **kmom10 grading text**: grading table has FX `54-` / F `50-` overlap in `index.mdx`; also check that "krav 3–6 optional" matches the 60-point table (6 × 10 but only krav 1–2 mandatory?). Needs teacher decision, see TEACHER_TODO.
17. **Add an "Uppdatera din fork" section** (Sync fork, `git pull`, merge into the kmom branch) and a note about which template changes reach existing forks.
18. **Add "what green CI looks like"** to the setup text (Pages must be set to "GitHub Actions" or deploy fails) — the screenshots in `src/assets/pages-*.png` suggest this exists in some article; make sure kmom01 links to it.

## 3. Starter repos

19. **Add `reflections`-style or PR-template support for the reflection questions?** Today the reflection is the PR description. Option: a `.github/PULL_REQUEST_TEMPLATE.md` per kmom is not possible (one template), but the template could contain headings the correcting tool parses (`## kmom01`, question headings). Needs decision (TEACHER_TODO), and it makes AI-assisted correcting and checking much easier.
20. **CI check for unfilled reflection** (warn on empty PR body / placeholder text) — a small workflow on `pull_request` for `kmom*` heads.
21. **A meaningful `npm test`** (currently a stub) — lint plus, if feasible, a smoke test that `index.html` loads and the router renders (e.g. Playwright, optional).

## 4. Correcting (reuse `../correct`)

Goal: correct webapp PRs with the same TUI used for jsux, with better, course-grounded AI tips. `../correct` already implements the fetch-by-Action / assign-by-teacher / AI-tips / grade-via-gateway flow (see `../correct/CLAUDE.md`). Gaps for webapp:

22. **Two source repos.** `correct`'s config has one `sourceRepo`. Webapp submissions come from forks of `webapp-lager` (kmom01–06) **and** `webapp-project` (kmom10). Options: make `sourceRepos` a list in `config.ts`/`github.ts`/`assign.ts`/`templates/fetch-submissions.yml`, or run two instances. Recommended: a list; a record already carries `repo`.
23. **Course material mapping.** `review.ts` looks for `<kmom>/` or `<kmom>.md` in the course repo; this site has `src/content/docs/kmom/<kmom>.mdx` plus linked `uppgift/` and `kunskap/` pages. Add a per-course mapping (kmom page + the uppgift specs it links + the articles it links to), strip MDX/JSX (`<YouTube .../>`, imports), and keep it prompt-cacheable. Without the specs the AI cannot judge the requirements.
24. **Grading scales.** `grades.ts` has kmom01–06 = G/Ux/U and kmom10 = A–E/Fx/F for jsux. Check against webapp: kmom01–06 are probably G/Ux/U, kmom10 is a 60-point project judged per krav (10 points each) → grade via the total points table. Decide in TEACHER_TODO whether `correct` should help sum points per krav.
25. **Reflection in the PR body.** `review.ts` currently sends the diff; add the PR title/body (the reflection) as a separate, clearly labelled section and let the model check: every required question answered, length, evidence for each claim (e.g. "I tested on my phone") — without grading the prose quality for the teacher.
26. **Better correcting than jsux-correcter (design, do after 22–25):**
    - A **per-kmom checklist** (`checklists/kmomNN.yml` in the course site repo or here) derived from the spec requirements, so the AI tips and the teacher see the same requirement list: requirement → met / partly / not met / unclear, with file+line evidence. Structured output (JSON) instead of free bullets, rendered in the TUI.
    - **Run the real checks in CI, not in the AI**: the PR's lint/CI status, GitHub Pages deploy status and whether the deployed page loads should be fetched via `gh` and shown at the top of the review. The AI is told these results rather than guessing.
    - **Mechanical pre-checks** for webapp: web components used, router present, no framework, `manifest.json` + service worker for kmom06, JWT stored and sent, etc. — grep-level checks that run on the diff and feed the checklist.
    - **Student-facing feedback draft** in Swedish, short, tied to the checklist, editable (already supported via the editor block); keep AI consent gate (`.correct/consent.yml`).
    - **Calibration set:** keep 5–10 anonymised past submissions with the teacher's actual grade/feedback and run the prompt against them when changing it, to see drift (a `test/golden/` folder in `../correct`).
    - Never auto-post AI output; never decide the grade.
27. **Canvas gateway for course `webapp`.** `../canvas-gateway` has `correcting-webapp.mjs` and the `/submitnewpr` route; check that `POST /grade` accepts `course: "webapp"` and maps it to the right Canvas course/assignments (kmom01–06, 10), and that the two-repo case works.
28. **Create the assignments repo and teacher pool** for webapp (`teachers.txt`, `assignments.jsonl`, fetch Action with `CORRECT_SOURCE_REPO`). Needs the teacher list and a repo name (TEACHER_TODO).

## 5. Automatic uploads of files

The request was "automatic uploads of files and things like that"; not yet specified further. Candidate interpretations, to confirm in TEACHER_TODO:

29. **Student hand-in uploads → Canvas.** `canvas-create-hand-in.yml` already notifies Canvas on PR open. Extend so the gateway also attaches the reflection (PR body) and, for kmom10, the presentation video link/file, to the Canvas submission.
30. **Corrector overview upload.** The legacy `correct-and-sync-webapp.bash` rsyncs a generated HTML page to the BTH student server. If that overview is still wanted, add a `correct publish` step (or a GitHub Pages page in the assignments repo, written by the fetch Action) instead of the manual rsync.
31. **Teacher-side uploads:** publishing course-site changes / slides / feedback automatically. The site already deploys via `deploy.yml`.

## 6. Student runs

32. Run `/student-run kmom01` … `kmom06`, `kmom10` once the fork `efostud/webapp-lager` (and `efostud/webapp-project`) exists. Derive new TODO/TEACHER_TODO items from the logs, as for jsux.
