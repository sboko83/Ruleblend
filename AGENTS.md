# Ruleblend

Desktop app (KMP + Compose Desktop) managing AI-agent instruction blocks and MCP server configs.

Before architectural changes read: docs/ARCHITECTURE.md

Modules & layering (app -> mcp -> core):
- core: business logic, parsing, persistence; must not depend on app or mcp
- mcp: MCP server and integrations, facade over core; must not depend on app
- app: UI only

## Version

`appVersion` / `appBuild` in app/build.gradle.kts are the single source of truth.
Raise `appBuild` by one in every change that touches shipped code or resources.
Never raise `appVersion` unless asked.

## Commit

Commit messages in this project are in English.
Code, comments and CHANGELOG stay in English.

## Docs

Plans: docflow (run docflow status), not the bsv-docs PLAN genre

- All project docs are in English, unless the user asks for another language for a specific
  document. Exception: dedicated translations (README.ru.md, docs/ru/) — keep them in their language.
- CHANGELOG.md: one bullet per change under [Unreleased], English, worded from the user's side,
  no internal symbol names. No version bumps unless asked.
- docs/ARCHITECTURE.md: update when module layout, storage layout, file formats or invariants
  change. Skip for behaviour-neutral refactors.
- docs/ROADMAP.md: delete shipped items instead of ticking them.

## Rules:

- Use modern Kotlin Multiplatform conventions.
- In --mcp mode stdout is reserved for MCP protocol; use stderr for logs.
- Never modify content outside Ruleblend-managed regions.
  Exceptions: explicit user-invoked "Save to library" action with replace ticked; explicit confirmed deletion of a foreign skill directory or MCP config entry.
- All writes to user files must be atomic (temp + rename).
- Marker parser and import merge changes require unit tests.
- Raise the version in the bundled `SKILL.md` marker line whenever that file changes, and
  `MCP_ENTRY_VERSION` whenever the registration a connector writes changes. Neither follows
  `appBuild`: a bump reports every connected assistant as out of date.

# Code rules

## Cross-review
Review subagents live in `~/.zcode/agents/` (ZCode) or
`~/.config/opencode/agents/` (OpenCode): `reviewer-deepseek` and
`reviewer-glm` are the main reviewers, one per other model family;
`reviewer-strata` is the second reviewer. Task = the whole user request up to
its report, however many edits or commits it contains. Every such task that
changed code is reviewed once, **before its final commit**, when the diff the
task itself made (added + removed lines, lockfiles and generated files
excluded) is 30 lines or more; build/run config and dependency changes are
reviewed at any size. Launch the main reviewer from the other model family than
this session's model -- GLM session -> `reviewer-deepseek`, otherwise ->
`reviewer-glm` -- and relay its verdict in the report.

Review never blocks delivery. A run that comes back unusable (BLOCKED, empty,
silent, server down) is a broken brief, not a review: restart the same reviewer
with a corrected brief, **at most two retries in total**. After the second
failed retry, commit the finished task without a review and write one line in
the report: "review did not happen". Never stop the task with an error because
a reviewer failed: work went fine without reviews before.

One main reviewer per task, plus the second reviewer spawned in the same
message when its server is healthy. No chase of a slow or silent run beyond
the retry rule above.

Second reviewer: `reviewer-strata` is spawned in the same message as the main
one, only if its server answers healthy within 2 s: `curl -sf -m 2 <health>`,
where `<health>` is the Strata health URL for this machine -- the PC's LAN
address on port 8081, the mac's local relay on port 18081; both are written in
`docs/ai-models.md` (bsv-workspace) and `llm-local/docs/STRATA.md`. `-f`
matters: a 500/503 from a loading server must count as no answer. Otherwise
skip it silently. It is never a blocker: a spawn that
answers BLOCKED or hangs is noted in one line and not retried. It is free and
sees differently, so its findings are not dropped just because the main
reviewer missed them. Each of its findings is either fixed with a check or
assessed in the report with a reason (not a defect, disputed).

No review for docs-only diffs: markdown, CHANGELOG, docs/ and journal files,
comments inside configs. A config counts only when a value that affects
behaviour changed, not a comment. Throwaway scripts are skipped too; say why in
one line. When in doubt whether a change is docs-only, ask me once instead of
spawning.

### Calling a reviewer
The brief is yours to write; the reviewer only reads and judges.
1. Run the commands yourself: the task diff (added+removed lines; lockfiles and
   generated files excluded) and every search the review needs. In ZCode a
   reviewer has no shell; in OpenCode it has read-only git only. A brief that
   asks it to run or find something costs a wasted run and comes back BLOCKED.
2. The brief holds: the task in one paragraph, the acceptance criteria, the
   diff, and the list of files it may open. Nothing else -- no "run git diff",
   no "find the callers": that is your job. Do not put your own working notes,
   to-do items or author instructions into the brief: the reviewer cannot tell
   them from the rule text and reports them as defects.
3. A diff under ~400 lines goes into the brief as text. A larger diff goes to
   one file `/tmp/<project>-review.diff`, reused through the retry round and
   deleted when the task closes. One file per session, not one per review.
4. The verdict is `REVIEW: APPROVE | CHANGES_REQUESTED | BLOCKED` with findings
   as file:line.

### Waiting for the review
Spawn both reviewers in one message, write one line naming them, end the turn.
The completion notification resumes the session; polling of any kind is
forbidden -- see Background work. No notification after 30 minutes: check
once, stop the reviewer and read its output; empty output counts as a failed
review and follows the retry rule above.

### Delta
If the main reviewer requests changes: fix and send it the follow-up diff since
its last reply -- a continuation of the same review, not a new event; at most
one such round. After that one round the task closes on the reviewer's last
verdict: each remaining finding is fixed with a check or assessed in the
report with a reason (not a defect, disputed).

A task without review (below threshold, exempt, or retries exhausted) says why
in one line and closes on it. The next task starts after the current one
closed. The verdict is the text of the reviewer's last reply: a finished
background task is not an approval, and "review is pending" closes nothing.
For a task with acceptance metrics, tell the reviewer the criteria and ask it
to hunt for gaps (missing cases, missed findings), not to confirm quality.

## Delivery
A task with a written spec, or with more than three separate requirements,
gets a numbered checklist before work starts; where a spec exists and the
`spec-rules` profile is installed in this project, that profile governs the
checklist — otherwise build it from the spec itself. Each requirement closes
with proof — a command, a test, a grep result, a number. "Implemented and it
looks right" is not proof. A small task (a few lines, one requirement) gets no
checklist: the usual report is enough.
Done means every line closed, not the build being green. The only valid stop
is a named hard blocker plus what was tried.
Report by requirement, not by process: one line per requirement saying what
was done and what proves it.

## Verification in code
Size the check to the change: run the narrowest check that covers it (the
affected test, module, or target; build/typecheck for wiring changes) — that
counts as verified, not skipped. Full suite only when shared or core code
changed, or I ask. Expected run over ~5 minutes → say so and ask first.
Verify on the target platform/device/OS and name it.
Branch switch: re-run the gate before judging its result — shared build
artifacts (build/, DerivedData, target/) carry stale outputs and errors from
the previous branch, giving false red and false green.
Even without that gate, spot-check the boundaries, fallbacks and arguments
passed onward in whatever code the task touched.

## Scripting
Bulk or repetitive work: write a throwaway script instead of walking items
through tool calls. Check `tools/`, `scripts/`, and project CLI first. Reusable
→ project `tools/`, else scratchpad. Stdlib only; match the host shell. Print
the answer, not intermediate data. For checks that repeat or would otherwise
need screenshots or large raw output, write a script that prints a number or
pass/fail; for a one-off small read, read directly. Writes to project files:
dry run, show plan, then apply.

## Proof of wiring
A new class, layer, module, screen or endpoint is handed over only with proof
the production code calls it: grep by name outside tests and outside its own
folder, plus the path from an entry point (screen, endpoint, command). Tests
of an isolated class the app never calls prove nothing.

## Dead ends
"Impossible" is a hypothesis to test. After the third failed attempt at the
same approach, stop and ask.
