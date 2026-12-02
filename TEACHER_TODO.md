# TEACHER_TODO — actions and decisions only the teacher can take

Created 2026-12-02 from a first read of the repos (no student-run done yet). Legend: **[decide]** needs an answer before I can proceed · **[do]** external action. `T#` = `TODO.md` item.

## 1. Questions I need answered (one line each is enough)

- [ ] **[decide] What does "automatic uploads of files" mean?** (T29–T31) My guesses: (a) reflection/video attached to the Canvas submission automatically, (b) the corrector overview page currently rsynced by `correct-and-sync-webapp.bash` published automatically, (c) something else. I started with none of them.
- [ ] **[decide] Where is the reflection written?** Today: PR description, free text. Do you want fixed headings/template (makes `correct` checking easier, T19), or keep it free?
- [ ] **[decide] Two source repos in `correct`** (T22): OK to extend `correct` to a list of source repos (kmom01–06 `webapp-lager`, kmom10 `webapp-project`)? Or should kmom10 move into the same fork?
- [ ] **[decide] Who are the teachers in the pool** and which GitHub org/repo should hold `teachers.txt` / `assignments.jsonl` for webapp (T28)? Same assignments repo as jsux with a course key, or a new one?
- [ ] **[decide] Grades for webapp** (T24): kmom01–06 G/Ux/U? kmom10 summed from per-krav points (10 each) to A–F? Should `correct` help sum points per krav?
- [ ] **[decide] Grading table** (T16): FX `54-` vs F `50-` overlap in `index.mdx`; which of krav 3–6 are really optional vs. needed for D+? (Mandatory krav 1+2 = 20, reflection 30–40 → max 60?)
- [ ] **[decide] kmom10 hand-in:** `webapp-project` has no Canvas workflows (T4). Should it report to Canvas like `webapp-lager`?
- [ ] **[decide] Which "Veckans genomgång/föreläsning" videos stay** (T8); the same call you made for jsux (remove, keep demo videos).
- [ ] **[decide] Is there a course evaluation for webapp** I should read (like `course_evaluation_25.pdf` in jsux)? Put it in this folder and I will derive TODO items.
- [ ] **[decide] Test fork names.** I assume `efostud/webapp-lager` and `efostud/webapp-project`. Do they exist, and is SAML authorized for `gh` on `dbwebb-webapp` (jsux needed this: `gh auth refresh -h github.com -s repo` + SSO)?

## 2. External actions

- [ ] **[do] Course run dates**: update the study plan and lesson plan Google Sheets (linked from `index.mdx`) to January 2027, and confirm Tuesday/Wednesday/Thursday session times in the text.
- [ ] **[do] Canvas course link in kmom01** (`bth.instructure.com/courses/6949/assignments/62540`) must point at the 2027 course instance.
- [ ] **[do] Services**: confirm that `lager.emilfolino.se/v2`, `trafik.emilfolino.se`, `auth.emilfolino.se` and the chat server are up and will stay up through the course (T13). Is the jsux chat/OpenAI change in `order_api` relevant for webapp kmom05 chat?
- [ ] **[do] Gateway/Foundry access for correcting** for every teacher: `gh` authorized, Foundry key, gateway URL, course key `webapp` (T27).
- [ ] **[do] Videos** in kmom pages (setup, SAML, hand-in `PqbkxMyUGY8`, demos) are from earlier runs; decide which to re-record or replace by text (T8).
- [ ] **[do] Announce template changes to existing forks** once the "Uppdatera din fork" section exists (T17).

## 3. Done

- [x] Workspace created: `CLAUDE.md`, `TODO.md`, `TEACHER_TODO.md`, `student-run` skill, repos cloned from `dbwebb-webapp` (gitignored).
