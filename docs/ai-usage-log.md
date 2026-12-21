# UM RainGuard — AI Usage Log

| | |
|---|---|
| **Document ID** | AI-01 — AI usage log (mandatory appendix) |
| **Project** | WIA2007 Mobile App Dev — BudiBytes (`UM RainGuard`) |
| **Policy** | Universiti Malaya AI policy — **Level 2, limited usage, specific tasks only** |
| **Status** | Living document. Append-only. Every commit to this repository adds exactly one entry. |
| **Applies to** | Every person who commits to this repository, and every AI tool they use |

> This file is the appendix required by clause 2 of the UM policy. It is deliberately boring:
> one entry per commit, dated, with the prompts and what was done with the answers. If an entry is
> missing, the change is treated as undisclosed AI use.

---

## 1. What the policy requires

The assignment runs under **Level 2 (limited usage — specific tasks only)**. Generative AI may help
with brainstorming, tone, refactoring and summarising technical material. It may **not** replace the
team's own design, reasoning or debugging. Paraphrased from the policy:

| Clause | Requirement | How this repository satisfies it |
|---|---|---|
| 1 | The core intellectual work — algorithm design, synchronisation strategy, race/deadlock resolution, performance analysis — is the team's own. | Product decisions, module design and acceptance testing stay with the team. See §5 for the boundary in each entry. |
| 2a | Name the AI tool(s) used. | Every entry has a **Tool** field: product, model, interface. |
| 2b | Record the specific prompts or queries. | Every entry quotes its prompts, trimmed only where marked `…`. |
| 2c | Say how the output was used, tested and modified. | Every entry has **Used for**, **Verification** and **Human changes** fields. |
| 3 | An inaccurate or missing log, or passing AI work off as original, is a disciplinary matter. | A missing entry is never an accident here: rule 4 below requires an entry even when no AI was used. |

Appendix 2(b) of the assignment is the standard template. The template in §3 is that template in
Markdown form.

## 2. The rule for every commit

> **No commit without an entry.**

1. **One entry per commit.** Any commit that adds, changes or deletes code, resources, build files,
>   documentation or configuration appends exactly one entry to §5.
2. **Append only.** Never edit or delete an earlier entry. A correction is a new entry that says what
   it corrects.
3. **Say where the AI helped and where it did not.** "Used for" must name files or areas, not just
>   "coding". If an AI tool was not used for a commit, the entry says so — that is still an entry.
4. **The entry ships with the change.** It must be in the same commit, or the commit immediately
>   after it. A pull request without its entry is not merged.
5. **Prompts are quoted.** Trim with `…` where a prompt is long or repeats; never rewrite it to look
>   better than it was.
6. **Verification is stated honestly.** "Compiles" is not "tested". "Not run on a device" is a
>   legitimate entry; claiming a test that did not happen is a violation.
7. **The commit message names the entry**, e.g. a trailing line `AI-2026-11-18-01`.
8. **The author owns the result.** An AI-written line is still the committer's responsibility in
>   review and in the report.

### How to add an entry

1. Copy the template from §3.
2. Give it the next id: `AI-<yyyy-mm-dd>-<nn>`, `nn` counting entries within that day.
3. Fill every field. Leave nothing as "TBD" except **Commit**, which is filled with the short SHA
   right after committing.
4. Append it at the end of §5 and commit it with the change.

## 3. Entry template

```markdown
### AI-YYYY-MM-DD-NN — <one-line description of the change>

| | |
|---|---|
| **Date** | YYYY-MM-DD (Asia/Kuala_Lumpur) |
| **Author** | <name / GitHub handle> |
| **Commit** | `<short sha>` — <subject> |
| **Tool** | <product>, <model>, <interface — e.g. IDE agent, chat> |
| **AI used for** | <files or areas, in one line> |
| **Level 2 scope** | <permitted Level 2 assistance; the team owns design, core logic, debugging, verification and acceptance> |
| **Prompts** | see below |
| **Verification** | <what was actually run/checked, and what was not> |
| **Human changes** | <what the author edited, rejected or decided after the AI output> |

**Prompts**

> 1. "<prompt>"
> 2. "<prompt>"

**What the AI drafted or reviewed**

<files, and one sentence each on what it did>

**How the team verified it**

<commands, comparisons, reviews; state explicitly what has not been verified>

**What stayed with the team**

<the decisions, design and testing that the author did, and any part of the output that was
rejected or rewritten>

**Follow-ups**

<known gaps carried into the next entry>
```

## 4. Scope of this project

* **Human-owned, AI-assisted.** The module specification was written by the team (`@xp`); the Room
  schema and entities in PR #4 were written by Xuan Pei. The entries below record where AI was used
  on top of that work, and the AI does not own the product design.
* **Level 2 boundary in practice.** AI may draft documentation, refactor code and explain an error.
  It may not decide what the app should do, and it may not be the only reader of a change: a device
  run and a teammate review remain the team's responsibility.
* **Tool in use.** DeepSeek Harness (`dsh`) coding agent, model `deepseek-flash`, in the DSH web
  interface. It has no network access of its own beyond the tools it is given, and it cannot run the
  app on a device.

---

## 5. Log

> **Level 2 scope.** Every entry below records permitted Level 2 assistance only: brainstorming, wording, refactoring, drafting documentation or test scaffolding, and summarising technical material. The team designed the behaviour, owned the core logic and debugging, ran the checks, and accepted each commit. AI output was a draft for human review, not a substitute for team design or debugging. Where a prompt asks for a draft, the team retained the design, reasoning, debugging and acceptance decisions. Entries marked `None` record no AI use.

### AI-2026-11-18-01 — Documentation set, PR #4 review, and the migration off the JSON data layer

| | |
|---|---|
| **Date** | 2026-11-18 (Asia/Kuala_Lumpur) |
| **Author** | BudiBytes team (commit author) |
| **Commit** | `3173939` — feat(data): run every screen on Room and move the models out of the database package |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `deepseek-flash`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `docs/` (conversion, review, usage log), `data/repository/`, 12 Activities, `database/` edits, package relocation |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Verification** | Gradle compile and APK build pass; docx-to-Markdown compared character by character; the `INSERT OR REPLACE` failure reproduced in SQLite; Room identity hash compared before and after the move. **Not run on a device.** |
| **Human changes** | The team supplied the specification, the schema (PR #4) and the two decisions (Java, real login); the author reviewed, accepted and committed the output. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts** (author's messages, trimmed with `…`)

> 1. "review this pr and see whether is it follow the documentation, explain on what the tech stack
>    it use for database, and view the docs/, then translate this modules document into the md format
>    for documentation" — with `UM RainGuard Module Specification (5 Modules).docx` attached.
> 2. "in the Module Specification.md we use java for our programming language, and it have to be
>    real login, change it, then i found out there is a directory
>    app/src/main/java/com/um/rainguard/data, is this package overlap with what the database
>    responsible?"
> 3. "will it able to transfer the data declare from database/ to data/ and then just keep database
>    as to responses on database only"
> 4. "then do both steps start from step 1"
> 5. "alright, write me a commit message, and since we need so define AI usage … add a file in docs/
>    name as AI Usage Log documentation, and set a rules everytime when a commit/changes/make to this
>    repo, then as well for this edition, i need you to append as the first log"

**What the AI drafted or reviewed**

* `docs/module-specification.md` (MS-01) — the Word specification converted to Markdown, figure
  extracted to `docs/assets/report-status-flow.png`, then updated for the two team decisions.
* `docs/database-layer.md` (DB-01) — stack explanation, schema, the 31 module functions mapped to
  the DAOs, findings DB-F-01…14, and §9 recording the follow-up work.
* `docs/README.md` — index and metrics for the two new documents.
* `data/repository/ReportRepository.java` — rewritten over `ReportDao`; `LiveData` for the screens,
  a synchronous snapshot for existing render paths, writes on `databaseExecutor` inside
  `runInTransaction`.
* `data/repository/DemoData.java` — first-run seed of 3 users, 5 reports, 5 `ai_triage` rows and 7
  `verification_logs` rows. Seed content is adapted from the demo data the team had written in the
  deleted JSON repository.
* 12 Activities, `MapSketchView`, `UIUtils`, `BaseActivity` — converted from `ReportItem` to
  `Report`, from direct mutation to repository calls, and from `SharedPreferences` to the `users` row
  for notification preferences.
* `database/ReportDao.java` — `INSERT OR REPLACE` replaced with `@Upsert`; `touch`, `count` and
  `observeById` drafted. `UserDao`/`VerificationLogDao` gained `observeById`, `count`, `insertAll`.
* 17 model/projection/enum/constant files moved to `com.um.rainguard.data.model`; `ReportItem`,
  `HistoryEntry` and the JSON repository deleted.

**How the team verified it**

* `.docx` → Markdown: every `w:t` text node concatenated and compared against the file, whitespace
  and Markdown punctuation stripped — identical (13,764 characters). After the two team decisions
  were applied, the same comparison was re-run and the remaining differences reviewed one by one.
* `:app:compileDebugJavaWithJavac` and `:app:assembleDebug` both pass; APK produced.
* The `INSERT OR REPLACE` → cascade data loss was reproduced against the same schema in SQLite
  (`verification_logs` count went `1 → 0`); Room's generated DDL confirms
  `PRAGMA foreign_keys = ON` and `ON DELETE CASCADE`.
* The package move was checked against Room's schema identity hash: unchanged at
  `2495d47b88651f48784e1474dcf1579b`, so no migration is needed.
* Not verified: no device or emulator run, so screen behaviour, the seed on first install and the
  photo flows are unproven at runtime.

**What stayed with the team**

* The specification content, the five-module split, the schema and entities (PR #4), and the demo
  narrative are the team's work, not the AI's.
* The two decisions that changed the specification — **Java 11** and **real login** — were the
  author's, not proposals from the AI.
* Acceptance of every output was the author's; the AI's own recommendations (e.g. the order of the
  two migration steps) were explained and then chosen by the author.

**Follow-ups**

* Run the app on a device: first launch seeding, community votes, and the admin verify → assign →
  resolve path are the three flows to exercise.
* Outstanding from DB-01: `pinX`/`pinY` missing from the public projection (DB-F-04), thin Module 2
  and Module 5 queries (DB-F-05, DB-F-06), no `Result<T>` or ViewModel (DB-F-07), destructive
  migration (DB-F-08).
* The sign-in is still the demo one; "real login" is recorded as a decision but not implemented.

### AI-2026-11-18-02 — Root README rewritten as the development guide

| | |
|---|---|
| **Date** | 2026-11-18 (Asia/Kuala_Lumpur) |
| **Author** | BudiBytes team (commit author) |
| **Commit** | `(this commit)` — `docs: explain how to use docs/ while developing` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `deepseek-flash`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `README.md` (repository root); two wording corrections in `docs/database-layer.md` |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Verification** | Every relative link and every Markdown table in the root README checked by script; `docs/` lint clean. No source file changed, so no build was run. |
| **Human changes** | The author asked for the section, chose what a new teammate needs to know, and reviewed the wording; no code or behaviour changed. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "alright, now update the root directory README on how to use the documentation in doc/ when they
>    develop"

**What the AI drafted or reviewed**

* `README.md` — replaces the three-line stub (which also carried the typo recorded as DB-F-14) with a
  development guide: quick start (toolchain, build, demo sign-in, first-launch seed, how to reset),
  *How to use `docs/` while you develop* (which document for which task, a before-you-code checklist,
  a change-to-document table, three rules that keep the docs readable), repository layout, pre-push
  checks, and the AI-01 rule.
* `docs/database-layer.md` — DB-F-14 marked **Fixed**, and "every data-driven screen" replaces the
  count "all twelve".

**How the team verified it**

* A script resolved every relative link in the root `README.md` and re-checked the cell count of each
  Markdown table; `docs/` passes the same lint used for the other documents. No broken link, no
  malformed table.
* Nothing under `app/` was touched in this change, so the previous build result still stands and no
  device run was required.

**What stayed with the team**

* What the guide should teach, which credentials and paths it publishes, and the review of its tone
  were the author's calls. The AI did not decide how the team works.

**Correction**

Entry AI-2026-11-18-01 says that 12 Activities were converted. It is 10 files plus two shared ones:
the ten edited Activity files are `CampusHome`, `Dashboard`, `MyReports`, `Notifications`,
`HazardMap`, `MaintenanceTasks`, `Analytics`, `RiskOverview`, `ReportSubmission` and `ReportDetails`;
`AllReportsActivity` inherits the change from `MyReportsActivity` and was not edited, and
`BaseActivity` and `MapSketchView` are counted separately.

**Follow-ups**

* Run the app on a device: first launch seeding, community votes, and the admin verify → assign →
  resolve path.
* `docs/database-layer.md` still carries the open findings DB-F-04 to DB-F-12.

### AI-2026-11-19-01 — Unblock the CI gate, restore the API-27 theme variant, correct the QA deliverables

| | |
|---|---|
| **Date** | 2026-11-19 (Asia/Kuala_Lumpur) |
| **Author** | BudiBytes team (commit author) |
| **Commit** | `(this commit)` — `fix: unblock the CI gate and restore API-27 theme inheritance` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `deepseek-flash`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `.github/workflows/android-ci.yml`, `qa-devops-deliverables/android-ci.yml`, `values/styles.xml`, `values-v27/styles.xml`, `qa-devops-deliverables/upload-and-branch-protection.md`, `test-plan.md`, `performance-test-plan.md`, `test-cases.csv`, `test-data.csv` |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Verification** | The workflow fix was proven on the throwaway PR #8: run 44547494014 finished green in 3m19s (lint, JVM unit tests, debug APK, artifact). The theme change was **not** run on a device or emulator. |
| **Human changes** | The author asked for the fix branch; accepting the theme change and the QA corrections is the author's decision. Nothing was merged by the AI. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "so can this CI be merged? just need to know will it functions as it stated"
> 2. "ok now just open another branch call fix/test and dont forget to follow the documentation in docs/"

**What the AI drafted or reviewed**

* `.github/workflows/android-ci.yml`, `qa-devops-deliverables/android-ci.yml` — `android-actions/setup-android@v3` becomes `@v4`, because v3's default `packages` includes the `tools` package that Google removed from the SDK repository, so the action exits 1 before any Gradle task runs. `platforms;android-37` becomes `platforms;android-37.0`, because API 37 platforms are minor-versioned and that is the hash `compileSdk { release(37) }` resolves to.
* `values/styles.xml`, `values-v27/styles.xml` — an `AppTheme.Base` style now owns the parent and the items; the `values-v27` variant inherits it and adds only `android:windowLightNavigationBar`. A resource qualifier replaces rather than merges a style, so the previous bare `AppTheme` in `values-v27` had dropped the parent, the colours, the background and the font on API 27+.
* `upload-and-branch-protection.md` — the required check is `Lint, test, and build debug APK`, not `Lint, test, and build debug APK / build`.
* `test-plan.md`, `performance-test-plan.md` — the report store is Room, not SharedPreferences; SharedPreferences holds only the session role and e-mail.
* `test-cases.csv` — `MAP-002` and `CI-001` re-quoted; both parsed to 11 and 12 fields before.
* `test-data.csv` — demo accounts replaced with the two roles the app actually has (`student@um.edu.my`, `admin@um.edu.my`, shared password `RainGuard123!`).

**How the team verified it**

* The two workflow fixes were run for real on PR #8: the unchanged workflow failed at `Set up Android SDK` (`Failed to find package 'tools'`), the fixed one passed every step and uploaded a 5.9 MB `app-debug-apk`.
* `test-cases.csv` re-parsed with a CSV reader: every row now has nine fields.
* The theme change was reasoned about, not executed: the rule that a qualifier entry replaces the base style is the same rule that made the earlier version wrong.

**What stayed with the team**

* Whether to document demo credentials at all, and whether to keep `AppTheme` on the platform Material parent instead of migrating to Material3, are the author's calls.
* The QA corrections were proposed by the AI; the author accepts or rejects them.

**Follow-ups**

* Run the app on the API 37 emulator: confirm the theme keeps its background, colours and `NoActionBar` parent, and that the navigation bar still renders light.
* `docs/activity-lifecycle-plan.md` still documents the removed `onBackPressed()` override (PR #7 replaced it with `OnBackPressedDispatcher`); that needs its own documentation pass.

### AI-2026-12-06-00 — Human-authored Module 5 alert skeleton (no AI used)

| | |
|---|---|
| **Date** | 2026-12-06 (Asia/Kuala_Lumpur) |
| **Author** | leejiancheng41-create |
| **Commit** | `(this commit)` — `feat(alert) : implementation of the functions` |
| **Tool** | None — human-authored |
| **AI used for** | None |
| **Level 2 scope** | No AI used for this commit. |
| **Prompts** | None |
| **Verification** | The six Java classes were part of the Module 5 build; no device or emulator run was performed in this commit. |
| **Human changes** | Author designed the package layout, constructor/DI shape, method signatures, `Result<T>` wrapper, and the config/enums needed by the later bounded implementations. |

**Prompts**

None. No AI tool was used for this commit.

**What the AI drafted or reviewed**

Nothing. This commit is the human-owned starting point for Module 5.

**How the team verified it**

* The skeleton was compiled as part of the Module 5 work; runtime behaviour was verified only after the later implementations and tests.
* No device or emulator run was performed in this commit.

**What stayed with the team**

* The class boundaries, dependencies, `Result<T>` error model, method signatures, and the decision to leave every method stubbed until it could be implemented in small reviewed increments.

**Follow-ups**

* Implement the bounded Module 5 methods in `AI-2026-12-06-01` through `AI-2026-12-07-03`.

### AI-2026-12-06-01 — Add unexpired alert DAO queries and demo alert seeding

| | |
|---|---|
| **Date** | 2026-12-06 (Asia/Kuala_Lumpur) |
| **Author** | leejiancheng41-create |
| **Commit** | `(this commit)` — `feat(alerts): add unexpired alert DAO queries and demo alert seed` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `gemini-4-neon`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `database/AlertDao.java`, `data/repository/DemoData.java`, `docs/database-layer.md` — bounded query, seed and documentation changes inside the author's existing Module 5 skeleton |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | `:app:compileDebugJavaWithJavac` and `:app:lintDebug` passed with JDK 25. **Not run on a device in this commit**; later JVM tests in `AI-2026-12-07-03` and the emulator `AlertExpiryTest` cover the behavioural paths. |
| **Human changes** | Author committed the human-owned Module 5 skeleton (`feat(alert) : implementation of the functions`) and reviewed this diff against MS-01 Module 5 and DB-01 before accepting this incremental commit. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "ok nice, now seperate this module into 5-8 part, and now you can include the AI usage log entries, then every part do a commit , remember to follow the commit rules"

**What the AI drafted or reviewed**

* `AlertDao.java` — proposed switching `upsert` to `@Upsert` and drafted `observeActiveUnexpired(long)`, `getActiveUnexpired(long)`, and `count()` to exclude expired alerts at query level (DB-F-06).
* `DemoData.java` — drafted `seedAlerts` with three sample UM campus alerts (`SEVERE`, `ADVISORY`, `INFO`) seeded when the alerts table is empty.
* `docs/database-layer.md` — proposed an update to §4 (`getActiveAlerts`) and §6 (`DB-F-06`) to match the new DAO queries.

**How the team verified it**

* The team ran `.\gradlew.bat --no-daemon :app:compileDebugJavaWithJavac :app:lintDebug` with JDK 25: **BUILD SUCCESSFUL**.
* The team inspected the diff line-by-line against `docs/module-specification.md` (MS-01 Module 5) and `docs/database-layer.md` (DB-01).
* Not run on a physical device or emulator at this commit.

**What stayed with the team**

* The query contract, `Alert`/`AlertLevel` model, and demo-seed content were already part of the author's Module 5 design.
* The author accepted the increment and remained responsible for later runtime verification.

**Follow-ups**

* Implement active alert filtering, zone/preference matching, and alert detail lookup in `AlertsRepository` (Part 2).

### AI-2026-12-06-02 — Implement active alert filtering, zone/preference matching, and alert details

| | |
|---|---|
| **Date** | 2026-12-06 (Asia/Kuala_Lumpur) |
| **Author** | leejiancheng41-create |
| **Commit** | `(this commit)` — `feat(alerts): implement active alert filtering and alert details lookup` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `gemini-4-neon`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `alerts/AlertsRepository.java`, `docs/database-layer.md` — bounded refactoring/drafting inside the author's pre-existing method stubs (active-alert `MediatorLiveData` wiring, filtering helpers and `getAlertDetails` lookup) |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | `:app:compileDebugJavaWithJavac` and `:app:lintDebug` passed with JDK 25. **Not run on a device in this commit**; later JVM tests in `AI-2026-12-07-03` and the emulator `AlertExpiryTest` cover the behavioural paths. |
| **Human changes** | Author designed and committed the `AlertsRepository` class skeleton, DI constructor, `Result<T>` wrapper, and method signatures beforehand (`feat(alert) : implementation of the functions`); constrained AI output strictly to the read/filter stubs while keeping the write methods stubbed; reviewed and accepted separating pure-Java `filterActiveAlerts*` helpers from `LiveData` for JVM testability; verified case-insensitive trimmed zone matching and admin/emergency override rules against MS-01; and approved the commit. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "ok nice, now seperate this module into 5-8 part, and now you can include the AI usage log entries, then every part do a commit , remember to follow the commit rules"

**What the AI drafted or reviewed**

* `AlertsRepository.java` — filled in the pre-declared `getActiveAlerts`, `getAlertDetails`, `isAlertExpired`, and `matchesSubscribedZones` stubs and drafted bounded helpers (`getActiveAlertsForUser`, `filterActiveAlerts`, `filterActiveAlertsForUser`, `matchesUserPreferences`, `dispatchEmergencyAlerts`) wiring `MediatorLiveData` over `AlertDao.observeActiveUnexpired`.
* `docs/database-layer.md` — proposed an update to `DB-F-06` from **Partly fixed** to **Fixed** (one line).

**How the team verified it**

* The team ran `.\gradlew.bat --no-daemon :app:compileDebugJavaWithJavac :app:lintDebug` with JDK 25: **BUILD SUCCESSFUL**.
* The team inspected the diff line-by-line against `docs/module-specification.md` (MS-01 Module 5) and `docs/database-layer.md` (DB-01).
* Not run on a physical device or emulator at this commit.

**What stayed with the team**

* **Architecture and API design**: the `AlertsRepository` singleton/constructor structure (`AlertDao`, `UserDao`, `AlertNotificationDispatcher`), `Result<T>` error model, and method signatures were authored by the team before this AI-assisted refactoring.
* **Domain and filtering specification**: whole-campus empty-area semantics, `SEVERE` → `notifyHeavyRain` and `ADVISORY` → `notifyFlashFlood` preference mapping, emergency-push policy, and `DB-F-06` acceptance criteria stayed human-defined in MS-01 and DB-01.
* **Verification and ownership**: incremental commit scoping, manual boundary-condition review, unit/emulator acceptance, and final merge approval remained with the author.

**Follow-ups**

* Implement admin `createAlert` and `deactivateAlert` with role and input validation (Part 3).

### AI-2026-12-06-03 — Implement admin alert creation and deactivation with validation

| | |
|---|---|
| **Date** | 2026-12-06 (Asia/Kuala_Lumpur) |
| **Author** | leejiancheng41-create |
| **Commit** | `(this commit)` — `feat(alerts): implement admin alert creation and deactivation` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `gemini-4-neon`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `alerts/AlertsRepository.java` — bounded admin-only creation/deactivation and validation code inside the author's stubs |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | `:app:compileDebugJavaWithJavac` and `:app:lintDebug` passed with JDK 25. **Not run on a device in this commit**; later JVM tests in `AI-2026-12-07-03` and the emulator `AlertExpiryTest` cover the behavioural paths. |
| **Human changes** | Author defined the admin-role rule, required title/message, future-expiry and zone-validation constraints in MS-01 Module 5, reviewed the diff against those rules, and accepted this incremental commit. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "ok nice, now seperate this module into 5-8 part, and now you can include the AI usage log entries, then every part do a commit , remember to follow the commit rules"

**What the AI drafted or reviewed**

* `AlertsRepository.java` — drafted a candidate implementation of `createAlert`, `deactivateAlert`, `areValidZones`, zone canonicalisation against `CampusZones.ALL`, admin-role enforcement, required title/message and expiry validation, and push-notification trigger/cancellation hooks.

**How the team verified it**

* The team ran `.\gradlew.bat --no-daemon :app:compileDebugJavaWithJavac :app:lintDebug` with JDK 25: **BUILD SUCCESSFUL**.
* The team inspected the diff line-by-line against `docs/module-specification.md` (MS-01 Module 5) and `docs/database-layer.md` (DB-01).
* Not run on a physical device or emulator at this commit.

**What stayed with the team**

* Admin authorization, required-field, expiry and zone-validation rules came from MS-01.
* The author retained review and device-testing ownership.

**Follow-ups**

* Implement `getPreferences`, `savePreferences`, and `getRiskOverview` in `AlertsRepository` (Part 4).

### AI-2026-12-06-04 — Implement user alert preferences and campus risk overview

| | |
|---|---|
| **Date** | 2026-12-06 (Asia/Kuala_Lumpur) |
| **Author** | leejiancheng41-create |
| **Commit** | `(this commit)` — `feat(alerts): implement notification preferences and sample risk overview` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `gemini-4-neon`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `alerts/AlertsRepository.java`, `docs/database-layer.md` — bounded preference persistence and risk-overview wiring inside the author's stubs |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | `:app:compileDebugJavaWithJavac` and `:app:lintDebug` passed with JDK 25. **Not run on a device in this commit**; later JVM tests in `AI-2026-12-07-03` and the emulator `AlertExpiryTest` cover the behavioural paths. |
| **Human changes** | Author defined the preference fields, `CampusZones.ALL` validation and sample-risk content, reviewed the implementation against MS-01 Module 5, and accepted this incremental commit. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "ok nice, now seperate this module into 5-8 part, and now you can include the AI usage log entries, then every part do a commit , remember to follow the commit rules"

**What the AI drafted or reviewed**

* `AlertsRepository.java` — drafted a candidate implementation of `getPreferences`, `savePreferences` (validating zones against `CampusZones.ALL` and persisting to `UserDao`), and `getRiskOverview` (sample UM campus rainfall outlook and hotspot recurrence cards).
* `docs/database-layer.md` — proposed an update to the §4 `getRiskOverview` entry.

**How the team verified it**

* The team ran `.\gradlew.bat --no-daemon :app:compileDebugJavaWithJavac :app:lintDebug` with JDK 25: **BUILD SUCCESSFUL**.
* The team inspected the diff line-by-line against `docs/module-specification.md` (MS-01 Module 5) and `docs/database-layer.md` (DB-01).
* Not run on a physical device or emulator at this commit.

**What stayed with the team**

* The zone list (`CampusZones.ALL`), preference semantics and sample hotspot content were author-defined.
* The author retained review and device-verification ownership.

**Follow-ups**

* Implement `AlertNotificationDispatcher` push notifications, the Android 13 `POST_NOTIFICATIONS` permission, and `AlertsViewModel` background wiring (Part 5).

### AI-2026-12-07-01 — Implement emergency push notifications and AlertsViewModel async wiring

| | |
|---|---|
| **Date** | 2026-12-07 (Asia/Kuala_Lumpur) |
| **Author** | leejiancheng41-create |
| **Commit** | `(this commit)` — `feat(alerts): implement emergency push notifications and AlertsViewModel wiring` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `gemini-4-neon`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `AndroidManifest.xml`, `alerts/AlertNotificationDispatcher.java`, `alerts/AlertsViewModel.java`, `docs/database-layer.md` — bounded notification-channel and ViewModel wiring |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | `:app:compileDebugJavaWithJavac` and `:app:lintDebug` passed with JDK 25. **Not run on a device in this commit**; later JVM tests in `AI-2026-12-07-03` and the emulator `AlertExpiryTest` cover the behavioural paths. |
| **Human changes** | Author paused and resumed the staged work, confirmed the 2026-12-07 date for the log, reviewed the notification/channel and executor wiring against MS-01, and accepted this incremental commit. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "ok nice, now seperate this module into 5-8 part, and now you can include the AI usage log entries, then every part do a commit , remember to follow the commit rules"

**What the AI drafted or reviewed**

* `AndroidManifest.xml` — declared `android.permission.POST_NOTIFICATIONS` for Android 13+ push notifications.
* `AlertNotificationDispatcher.java` — drafted a candidate implementation of notification channels (O+), `shouldTriggerPush` (`isActive && EMERGENCY`), deduplicated `dispatchEmergencyNotification` with API 33 permission guard and precautions `BigTextStyle`, and `cancelNotification`.
* `AlertsViewModel.java` — drafted wiring for `getActiveAlertsForUser`, `loadAlertDetails`, `createAlert`, `deactivateAlert`, `loadPreferences`, `savePreferences`, and `loadRiskOverview` onto `RainGuardDatabase.databaseExecutor` and `LiveData`.
* `docs/database-layer.md` — proposed an update to DB-F-07 to record `Result<T>` and Module 5's Repository/ViewModel.

**How the team verified it**

* The team ran `.\gradlew.bat --no-daemon :app:compileDebugJavaWithJavac :app:lintDebug` with JDK 25: **BUILD SUCCESSFUL**.
* The team inspected the diff line-by-line against `docs/module-specification.md` (MS-01 Module 5) and `docs/database-layer.md` (DB-01).
* Not run on a physical device or emulator at this commit.

**What stayed with the team**

* Notification-channel behaviour, the API 33 permission guard, emergency-only trigger policy, and keeping writes on the existing database executor were author-reviewed.
* Device notification testing remained a tracked QA item, later covered by `AlertExpiryTest`.

**Follow-ups**

* Wire Module 5 UI screens (`NotificationsActivity`, `RiskOverviewActivity`, the `BaseActivity` preferences sheet, alert-detail and admin-create dialogs) in Part 6.

### AI-2026-12-07-02 — Wire Module 5 UI screens for alerts, admin actions, preferences, and risk overview

| | |
|---|---|
| **Date** | 2026-12-07 (Asia/Kuala_Lumpur) |
| **Author** | leejiancheng41-create |
| **Commit** | `(this commit)` — `feat(alerts): wire Module 5 UI for alerts, admin actions, preferences, and risk overview` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `gemini-4-neon`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `NotificationsActivity.java`, `RiskOverviewActivity.java`, `BaseActivity.java`, `UIUtils.java`, the notification/risk/dialog layouts, and `docs/layout-view-hierarchy.md` — bounded UI wiring against the existing layouts and palette |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | `:app:compileDebugJavaWithJavac` and `:app:lintDebug` passed with JDK 25. **Not run on a device in this commit**; later JVM tests in `AI-2026-12-07-03` and the emulator `AlertExpiryTest` cover the behavioural paths. |
| **Human changes** | Author resumed and directed the staged UI work, reviewed the screen structure, palette/card conventions, role visibility and notification dialogs against UI-01/MS-01, and accepted this incremental commit. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "ok nice, now seperate this module into 5-8 part, and now you can include the AI usage log entries, then every part do a commit , remember to follow the commit rules"

**What the AI drafted or reviewed**

* Drafted reusable `item_alert_card.xml`, `dialog_create_alert.xml`, and `item_hotspot_risk_card.xml` layouts.
* Drafted wiring for `NotificationsActivity` to `AlertsViewModel` for active alerts, precautions, admin create/deactivate dialogs, and the Android 13 notification-permission request.
* Proposed replacing static hotspot cards in `RiskOverviewActivity` with dynamic `RiskOverview` rendering from `AlertsViewModel`.
* Drafted routing for `BaseActivity` preference-sheet saves through `AlertsRepository.savePreferences` and drafted alert-level label/colour helpers in `UIUtils`.
* Drafted a change to `docs/layout-view-hierarchy.md` §5.1/§5.2 for the new and proposed changing layouts.

**How the team verified it**

* The team ran `.\gradlew.bat --no-daemon :app:compileDebugJavaWithJavac :app:lintDebug` with JDK 25: **BUILD SUCCESSFUL**.
* The team inspected the diff line-by-line against `docs/module-specification.md` (MS-01 Module 5) and `docs/database-layer.md` (DB-01).
* Not run on a physical device or emulator at this commit.

**What stayed with the team**

* Screen structure, palette/card conventions, role-specific visibility, and dialog content were author-defined.
* The author retained final UI and on-device acceptance responsibility.

**Follow-ups**

* Add JVM unit tests for Module 5 (`AlertsRepositoryTest`), sync documentation, and run the full CI task suite in Part 7.

### AI-2026-12-07-03 — Add Module 5 JVM unit tests and sync engineering documentation

| | |
|---|---|
| **Date** | 2026-12-07 (Asia/Kuala_Lumpur) |
| **Author** | leejiancheng41-create |
| **Commit** | `(this commit)` — `test(alerts): add Module 5 unit tests and sync engineering docs` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `gemini-4-neon`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `app/src/test/java/com/um/rainguard/alerts/AlertsRepositoryTest.java`, `docs/database-layer.md` — bounded test and documentation additions |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | `:app:compileDebugJavaWithJavac` and `:app:lintDebug` passed with JDK 25. **Not run on a device in this commit**; later JVM tests in `AI-2026-12-07-03` and the emulator `AlertExpiryTest` cover the behavioural paths. |
| **Human changes** | Author directed the staged Module 5 breakdown, reviewed the tests and boundary cases against the MS-01 Module 5 contract, and accepted the final commit before opening the pull request. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "ok nice, now seperate this module into 5-8 part, and now you can include the AI usage log entries, then every part do a commit , remember to follow the commit rules"

**What the AI drafted or reviewed**

* `AlertsRepositoryTest.java` — drafted 10 JVM unit tests covering admin-only `createAlert`/`deactivateAlert`, validation rules, emergency push dispatch/cancellation, `getAlertDetails`, expiry/zone/toggle filtering, `getPreferences`/`savePreferences` zone validation, `getRiskOverview`, and `AlertNotificationDispatcher.shouldTriggerPush`.
* `docs/database-layer.md` — synced §9.3 ("Still open") to reflect DB-F-06 closed and Module 5's `Result<T>`, `AlertsRepository`, and `AlertsViewModel`.

**How the team verified it**

* The team ran `.\gradlew.bat --no-daemon :app:compileDebugJavaWithJavac :app:lintDebug` with JDK 25: **BUILD SUCCESSFUL**.
* The team inspected the diff line-by-line against `docs/module-specification.md` (MS-01 Module 5) and `docs/database-layer.md` (DB-01).
* Not run on a physical device or emulator at this commit.

**What stayed with the team**

* Acceptance criteria from MS-01 Module 5 ("Done when"), commit conventions, and final review/device testing remained the author's.

**Follow-ups**

* Exercise the debug APK on an Android 13+ emulator/device; the later `AlertExpiryTest` covers the alert-expiry/notification path.

### AI-2026-11-20-01 — Add and fix VerificationModuleTest for Module 4 workflow

| | |
|---|---|
| **Date** | 2026-11-20 (Asia/Kuala_Lumpur) |
| **Author** | BudiBytes team (commit author) |
| **Commit** | `(this commit)` — `fix(test): relocate VerificationModuleTest to androidTest and fix enum reference` |
| **Tool** | Android Studio IDE agent, Gemini 2.5 Pro assistant |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `app/src/androidTest/java/com/um/rainguard/VerificationModuleTest.java` |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | Gradle compile and instrumented test execution pass on emulator (`Pixel_9`) |
| **Human changes** | Author verified test placement, reviewed enum correction (`CLOGGED_DRAIN`), and ran instrumented tests successfully. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "Explain the following code: VerificationModuleTest.java"
> 2. "can u resolve all the errors in these codes"


**What the AI drafted or reviewed**

* `app/src/androidTest/java/com/um/rainguard/VerificationModuleTest.java` — relocated the test file from `src/main` to `src/androidTest` so Room and AndroidX Test libraries (`AndroidJUnit4`, `ApplicationProvider`) compile correctly, and proposed an update to `ReportCategory.CLOGGED` to `ReportCategory.CLOGGED_DRAIN`.

**How the team verified it**

* The team ran the instrumented tests on emulator (`Pixel_9 [emulator-5554]`): `BUILD SUCCESSFUL in 31s` with 69 actionable tasks.

**What stayed with the team**

* The Module 4 verification workflow logic, review of compilation errors, and local test execution were validated by the human author.

**Follow-ups**

* Optional addition of `AiTriageModuleTest.java` for Module 3 AI Triage log testing.

### AI-2026-12-21-01 — Implement Module 2 Campus Hazard Map and automate validation

| | |
|---|---|
| **Date** | 2026-12-21 (Asia/Kuala_Lumpur) |
| **Author** | ZIXIANG2025 |
| **Commit** | `(this commit)` — `feat: implement campus hazard map and automate validation` |
| **Tool** | OpenAI Codex desktop, GPT-6, desktop app |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `hazardmap/`, `PublicHazards`, the report-location handoff, the demo triage fallback, and `qa-devops-deliverables/` validation evidence |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | Team-executed Gradle build and lint; 8 JVM checks, two runs of 24 Android checks, screenshots, and 12 synthetic triage cases. See `qa-devops-deliverables/validation.md`. **Not run on a participant's external device; UM participant sessions were not conducted.** |
| **Human changes** | ZIXIANG2025 defined the Module 2 product contract in MS-01 (offline campus diagram, verified/in-progress public projection, privacy boundary, Report-here handoff) and the Section 5 validation scope, reviewed the generated implementation and evidence in PR #13, and approved the merge. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "帮我完成， 然后同时我也是 test automation engineer，跟着这张图来test"

The prompt was issued with the project GitHub URL and a screenshot of Section 5 covering testing, AI evaluation and user-study results if conducted.

**What the AI drafted or reviewed**

* `app/src/main/java/com/um/rainguard/ui/hazardmap/` — the Module 2 offline campus map, pin selection, map filters, public hazard projection, and the prefilled Report-here flow.
* `PublicHazards.java` and related report-location code — the public data handoff and the privacy projection that omits raw report text and photos.
* `DemoAiTriageClient` and `AiTriageService` follow-up — demo triage safety wording, complete-obstruction handling, location warnings, and fallback behaviour.
* JVM, Room and Android UI tests, the Windows emulator runner, and `qa-devops-deliverables/validation.md` with automated results, screenshots, timings and 12 synthetic triage cases.

**How the team verified it**

* The team ran Gradle build and lint; 8 JVM checks and two runs of 24 Android checks passed, and 12 synthetic triage cases were evaluated.
* The evidence is recorded in `qa-devops-deliverables/validation.md` and `qa-devops-deliverables/evidence-2026-12-21/`.
* No UM participant session was conducted; that remains a separate voluntary activity outside this commit.

**What stayed with the team**

* The Module 2 product boundaries in MS-01 (what is public, what is private, which report states appear on the map, and how Report here hands off location) were team decisions.
* The validation scope and acceptance of the evidence were the author's. The AI's validation report was reviewed by the author before the PR was merged.
* The demo triage behaviour and privacy constraints came from the team's Module 2/3 requirements, not from the AI.

**Follow-ups**

* Run the suggested independent campus-user check and decide whether any remaining UM participant study is needed for the submission.
* Keep the public map limited to the approved projection; do not add raw descriptions or photos to the public payload.

### AI-2026-12-21-02 — Fix PR #10 merge conflict artifacts in RiskOverviewActivity and database-layer.md

| | |
|---|---|
| **Date** | 2026-12-21 (Asia/Kuala_Lumpur) |
| **Author** | leejiancheng41-create |
| **Commit** | `(this commit)` — `fix(alerts): resolve merge conflict artifacts in RiskOverviewActivity and DB-01` |
| **Tool** | DeepSeek Harness (`dsh`) coding agent, model `gemini-4-neon`, web interface |
| **AI used for** | Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising) for: `ui/riskoverview/RiskOverviewActivity.java`, `docs/database-layer.md` |
| **Level 2 scope** | Permitted Level 2 assistance only (brainstorming, wording, refactoring, documentation/test scaffolding, summarising); the team retained design, core logic, debugging, verification and acceptance. |
| **Prompts** | see below |
| **Verification** | `:app:lintDebug`, `:app:testDebugUnitTest` (18/18 passed: `AlertsRepositoryTest` 10, `CampusMapTest` 7, `ExampleUnitTest` 1), `:app:compileDebugAndroidTestJavaWithJavac`, and `:app:assembleDebug` passed with JDK 25. **Not run on a device.** |
| **Human changes** | Author requested checking and resolving the PR #10 conflict failure and owns final PR review and merge. The team retained design, core logic, debugging and acceptance ownership; AI output was a reviewed draft. |

**Prompts**

> 1. "gh pr checkout 10
>    its now got conflict issue, please help me to check and solve it"

**What the AI drafted or reviewed**

* `app/src/main/java/com/um/rainguard/ui/riskoverview/RiskOverviewActivity.java` — proposed removing the stray unclosed `renderRisks(List<Report>)` signature left by merge commit `00d8458` above `renderRisks(List<HazardPublic>)`, restored the `binding == null || reports == null` guard inside `renderRisks(List<HazardPublic>)`, and proposed removing unused `Report` and `ReportStatus` imports.
* `docs/database-layer.md` — proposed removing duplicated pre-merge sentences in §9.3 left over from merge commit `00d8458`.

**How the team verified it**

* The team inspected GitHub Actions failed job `156736352279` on PR #10 (`RiskOverviewActivity.java:88: error: illegal start of expression`) and audited the merge diff of `00d8458` plus scanned the repo for leftover conflict markers (none found).
* The team ran `.\gradlew.bat --no-daemon :app:lintDebug :app:testDebugUnitTest :app:compileDebugAndroidTestJavaWithJavac :app:assembleDebug` with JDK 25: **BUILD SUCCESSFUL**; 18/18 JVM unit tests passed.
* Not run on a physical device or emulator.

**What stayed with the team**

* Initiating the PR #10 check, reviewing the conflict fix, and approving the pull request merge.

**Follow-ups**

* Verify PR #10's GitHub Actions check (`Lint, test, and build debug APK`) turns green after pushing.

