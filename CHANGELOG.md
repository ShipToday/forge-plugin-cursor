# Changelog

All notable changes to the Forge by ShipToday plugin for Cursor are documented
in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.33.0] - 2026-12-30

### Fixed
- While Forge waits for your answer or approval, it again holds changes made
  through the Linear connector. Linear renamed its tools on 2026-12-21, so
  creating, editing or deleting a ticket, comment, project or document could go
  through before you answered. Linear's customer and feature flag tools aren't
  held yet.

### Changed
- The Forge skill recognizes the Linear connector by its current tool names, and
  still by the older ones.

## [2.32.0] - 2026-12-29

### Added
- A session outside a workflow now shows what was done in the dashboard's
  Activities. At each silent check-in the agent adds one short line about the
  work and its stage. It is told never to name people or customers.

### Changed
- When one of your organization's Standards bears on a request and no step
  covers it, Forge adds a step or a sign-off for it and shows it before the
  run starts. Admins choose whether to include each one. Anyone else can leave
  one out by saying so, such as "skip step 3".
- Workflows in the Library that your organization hasn't added run only when
  you ask for one by name. Any other request that no workflow fits gets a
  one-time plan.
- The workflow skill explains that Forge's built-in workflows start switched
  off, so removing your organization's version of one stops it running.

## [2.30.0] - 2026-12-25

### Added
- Admins can manage Standards from chat. A Standard describes an outcome your
  organization or a team expects wherever it is relevant, such as "always
  assess operating costs". Forge shows the exact wording and who it covers,
  and saves only after you approve.
- Forge tells a standing expectation apart from a change to one workflow and
  from ordinary work, and takes each to the right place.

### Changed
- During a run, the agent considers your organization's Standards before each
  step, passes them on when it hands work to another agent, and reports a
  result for each one.
- When a Standard calls for a check the planned steps don't cover, Forge can
  show the added check before the run starts, and you can continue without it.

## [2.29.0] - 2026-12-21

### Changed
- Version matches Forge 2.29.0, which counts forked Claude Code sessions and
  spawned Codex agents correctly. Cursor does not report token usage, so
  nothing changes in Cursor.

## [2.28.0] - 2026-12-21

### Changed
- Version matches Forge 2.28.0, which counts the tokens of Claude Code Workflow
  agents. Cursor does not report token usage, so nothing changes in Cursor.

## [2.27.0] - 2026-12-14

### Added
- Admins can set a workflow's After completion handoffs by describing them
  to the workflow skill. When you describe work that comes after the main
  job, the skill asks whether it is a step in this workflow or another
  workflow offered once a run finishes, and who it is offered to. A handoff
  is saved as the workflow's After completion setting, without copying the
  workflow's steps.

## [2.26.0] - 2026-12-11

### Added
- After a run, Forge can offer what comes next as cards: a follow-up
  workflow your admin set up, one card for each handoff waiting for you (up
  to three), or one next workflow the run points to. In Cursor, each card's
  Start in a new session is a link that opens a chat with its prompt for you
  to confirm, and Do it here is a reply. Send a handoff's pickup prompt to
  start it.

## [2.24.0] - 2026-12-09

### Changed
- Feedback retains Forge error codes and references when available, so support
  can find the corresponding log entry.

## [2.23.0] - 2026-12-05

### Changed
- Clarified how Forge asks for decisions in Cursor. Pending workflow questions
  use numbered choices in chat so you can reply on your next turn. Feedback
  and workflow administration use a compatible native question tool when
  available, with numbered choices if the controls close unanswered.

## [2.22.0] - 2026-12-01

### Changed
- **The routing skill and hooks match Forge 2.22.0.** Forge now records work
  done outside a workflow whether or not it asks about a ticket. When an
  organization has the ticket question turned off, the routing skill posts the
  one completion Forge gives it without asking anything, and the session keeps
  its time checkpoints. The observer's directives now speak of the ticket
  offer rather than tracking.

## [2.21.0] - 2026-11-24

### Changed
- **Hooks match Forge 2.21.0.** That release lets a repo rule show the skill
  calls Forge saw: the plugin keeps a hash of the name of each skill a session
  runs (never the name itself) and adds it to the log each workflow update
  carries. Cursor's hooks cannot add that log to its updates, because they
  cannot rewrite a tool call. Behavior on Cursor is unchanged.

## [2.20.0] - 2026-11-22

### Changed
- **Hooks match Forge 2.20.0.** That release keeps a token capture that
  measured zero instead of dropping it, and skips placeholder usage counters
  and empty token events. Cursor exposes no per-session token usage, so its
  hooks capture nothing either way. Behavior on Cursor is unchanged.

## [2.19.0] - 2026-11-19

### Changed
- **The routing skill matches Forge 2.19.0.** When Forge can work out an
  approach for a request no workflow covers, the build option is now "Work it
  out and keep": Forge runs the request first and offers to keep its steps
  afterwards.

## [2.18.0] - 2026-11-16

### Changed
- **Hooks match Forge 2.18.0.** That release lets a workflow's record tell the
  test runs Forge saw from the ones only reported: the plugin keeps a hash of
  each shell command, its exit code and whether it ran a known test runner
  (never the command text), and adds that log to each workflow update. Cursor
  records these calls locally but cannot add them to its updates, because its
  hooks cannot rewrite a tool call. Behavior on Cursor is unchanged.

## [2.17.0] - 2026-11-13

### Changed
- **Hooks and the routing skill match Forge 2.17.0.** That release lets Forge
  remember the work item a finished run verified, so later questions about the
  same work skip a repeat tracking offer, and lets you save a discussion to that
  work item once. Cursor does not receive this context: its prompt hook cannot
  add context for the model, and its hooks do not pass the chat's id to Forge.
  Behavior on Cursor is unchanged.

## [2.16.0] - 2026-11-12

### Changed
- **Each tracking checkpoint records the time window it covers.** Session
  time sent to Forge now carries its start and end, so it is no longer counted
  twice or lost between checkpoints. On Cursor the window uses wall-clock time,
  because Cursor exposes no session log to plugins.

## [2.15.0] - 2026-11-09

### Changed
- **Workflow authoring no longer mentions AI maturity.** Resetting a
  workflow's policies is described as returning it to the recommended
  settings, matching Forge's single default approval rule.
- **Skills that report on the repository they work in always declare the
  read access they need.** The earlier exception for surveys that named
  each repository themselves is gone.

## [2.14.0] - 2026-11-06

### Changed
- **Editing a saved workflow sends only what changes.** When you change an
  existing workflow, Forge saves just the changed steps and fields against the
  version you read, so long workflows no longer get cut off, and a stale edit
  is refused instead of overwriting someone else's change.

### Fixed
- **A pending Forge question holds only writes.** While Forge waits for your
  answer, reads, web lookups and Cursor's own tools keep working; only tools
  that change something wait. GitHub's combined write tools are now recognized
  as writes.

## [2.13.0] - 2026-11-03

### Changed
- **Forge knows which repository you are in.** Forge now passes the current
  checkout's repository to every workflow start, so the practice it reads and
  the opening brief match the repository you are working in.

## [2.12.0] - 2026-11-01

### Changed
- **A snoozed session is not asked again.** After you snooze session tracking,
  Forge no longer asks every few turns whether to keep a record. A wake
  condition you chose is still checked, and you can ask Forge to track the
  session at any time.
- **Approaches Forge works out start straight away.** When Forge works out an
  approach for a request no workflow covers, it shows the approach and starts
  it in the same turn, without a separate Start question. You can stop it or
  change its steps at any time.

## [2.11.0] - 2026-11-01

### Changed
- **Workflow authoring no longer proposes a per-workflow AI coding policy.**
  The field was retired from the workflow-save format; workflows that already
  have one keep it.

## [2.10.0] - 2026-10-30

### Changed
- **Authored workflows can require the skills your project's own instructions
  require**, on the step where those instructions require them, as well as the
  skills found in every repository.
- **No team question when your plan has no team workflows.** When your org's
  plan doesn't include team workflows, authoring no longer asks where a new
  workflow lives: it is saved for the whole org, and the proposal says so in
  one line. If the plan can't be checked, the question is asked as before. A
  team-scoped save the plan doesn't allow is explained plainly, with an offer
  to save for the whole org instead.

## [2.8.0] - 2026-10-29

### Changed
- **"Keep a record?" is asked at most once a session.** After you decline
  it, Forge doesn't offer it again later in the same session. You can still
  ask Forge to track the session yourself, and the next session asks afresh.
  A snooze you chose ("remind me later") still comes back.
- **Workflows you author no longer need a closing feedback step.** Every
  run's recap already says how to send feedback, so the authoring skill
  doesn't add one. A baseline that has one keeps it unless you ask to drop it.
- **Removing an org's workflow configuration says what really happens.**
  Most built-in workflows stop running when their org configuration is
  removed, but a built-in that ships switched on keeps running, and the
  authoring skill now says so. A configuration that only switches a workflow
  on, renames it or limits who sees it is no longer treated as a broken
  override.

### Fixed
- **A workflow started in the middle of another no longer strands the first
  one.** The earlier run is held while the new one runs, with its own
  question and write lock, and it comes back when the new one ends.
  Previously it was refused until it was recovered.

## [2.7.0] - 2026-10-23

### Changed
- **A documents step can save its approved document into the repository.**
  When a step that writes documents routes an approved document into your
  repository, the agent may create or update that one document with `Write`,
  `Edit` or `apply_patch`, following the layout of the documents around it.
  It does not edit application code or configuration, and it does not
  commit, push or open a pull request to deliver the document.
- **Code-editing permission covers application code and other repository
  edits** beyond that single document.
- **Question guidance for Codex was revised again.** Nothing changes on
  Cursor: Forge's questions are still asked in the reply as numbered choices.

## [2.6.0] - 2026-10-10

### Added
- **Large workflow catalogs are read in full before Forge says nothing
  fits.** When the list of workflows is too long for one reply, Forge sends
  it in pages or with shortened entries, and the routing skill tells the
  agent how to read the rest. If a reply arrives cut short, the agent reads
  the catalog again before it reports that no workflow covers a request or
  offers to build one. Takes effect once the Forge server sends paged
  catalogs.

### Changed
- **Saving, deleting and sending always follow an explicit answer.** The
  workflow-authoring and feedback skills show the complete proposal or
  payload before they ask, act only on an explicit confirmation of what was
  shown, and ask again when it changes. A question that was merely
  delivered, or a preselected default, never counts as a yes.
- **Question guidance for Codex was revised.** The skills carry updated
  rules for Codex's question tools. Nothing changes on Cursor: Forge's
  questions are still asked in the reply as numbered choices.

## [2.5.0] - 2026-10-04

### Added
- **Workflow authoring starts from how your org works.** When Forge has a
  picture of how your team defines, builds, reviews and releases work, the
  authoring skill starts from it: its first question or proposal cites what
  it found, and a team skill is required on a step only when every surveyed
  repository has it. Skills found in fewer repositories are named as "use
  when present".
- **A request no workflow covers can still be worked out with Forge.** Forge
  proposes steps that fit the request, and the agent shows them to you and
  asks before anything starts; it never confirms them on your behalf.

## [2.4.0] - 2026-09-30

### Added
- **Authored skills say what they need to read.** When an admin authors a
  workflow with a new skill, the proposal now states what that skill must
  read before it runs (a linked ticket, the repository) and why, so it can
  be corrected before saving. A skill that uses a capability which depends
  on one of those reads gets it added, and the check runs again before the
  save. On an older Forge server the existing settings are kept as they are.

### Changed
- **Workflow authoring asks its fixed-choice questions together.** Where the
  workflow lives, who can run it, and whether the draft looks right are asked
  in one go instead of one by one, through the question UI when one is
  available. Scope is always asked: when no teams are found, the agent says
  so and still asks rather than assuming the whole org.

### Fixed
- **A finished workflow is no longer left looking active.** When two hooks
  wrote session state at the same moment, the one recording a workflow's
  completion could give up and lose it, leaving the finished run holding its
  write lock until the next re-sync. It now waits for the other write to
  finish.

## [2.3.5] - 2026-09-28

### Changed
- **Workflow proposals read as plain language.** When an admin authors a
  workflow, the proposal describes what each new step will do instead of
  pasting its instruction text, leaves out internal field and payload
  shapes, and uses plain Markdown. The exact instruction text is still
  available on request.

### Fixed
- **No false update warning when saving a new workflow.** The save
  confirmation now warns that a workflow stops receiving Forge's updates
  only when it is an override of an existing workflow. A brand-new
  workflow is described as new, with no Forge updates to miss.

## [2.3.4] - 2026-09-27

### Fixed
- Release a local recovery hold when the server confirms a workflow is gone or its idle deadline and recovery grace have passed.
- Avoid a write hold after a server-refused update, and clean up stale session and recovery files even when another file is corrupt.

## [2.3.3] - 2026-09-26

### Fixed
- Preserve workflow questions and write approvals across longer idle windows and recovery in a new session.
- Bind recovery to the requested workflow and keep safeguards in place until a valid server response arrives.

## [2.3.2] - 2026-09-26

Includes Forge plugin 2.3.2. No behaviour changes.

### Changed
- **Comments no longer mention ShipToday's internal tracking.** The hook
  comments no longer name internal ticket keys, server source files, test
  files, review labels or project phase names; each now describes the
  behaviour it refers to instead. An old entry below drops a phase label for
  the same reason.

## [2.3.1] - 2026-09-26

Includes Forge plugin 2.3.1, and with it the 1.24.1 to 2.3.0 changes, which
Cursor did not ship separately.

### Changed
- **Forge starts only when you ask for it by name.** Include `forge` or
  `@forge` in your message ("forge, implement PROJ-123"). A message that
  doesn't name Forge gets a normal response, even when it is about planning or
  shipping work or mentions a work item key. If a message only mentions Forge
  in passing, the agent asks whether you meant Forge before starting anything.
- **Forge asks its questions in the chat.** While a workflow runs, the agent
  asks each Forge question in its reply, as numbered choices, and waits for
  your next message. Cursor's question tool is not visible to plugin hooks, so
  an answer given there cannot be confirmed as yours and is not accepted.
- **Workflows run straight through.** There is no pause between steps. To end
  a run early, ask the agent to stop: the run ends with a recap of what it
  produced and which steps did not run, and it is not recorded as abandoned.
- **Step permissions are guidance, not blocks.** The hook no longer blocks
  tools outside a step's declared categories; the agent follows them from the
  step's instructions. The hook now holds tools in two situations only: while
  a question is waiting for you, and while a write is waiting for your
  approval.
- **Terminal commands are never checked.** `Shell` and `WriteShellStdin`
  pass every check whatever the command. The special cases added in 1.22.1
  and 1.23.1 for read-only inspection commands, installed-skill reads and
  visualization files are gone, because nothing needs an exception any more.
- **Workflow authoring asks more before it saves.** It suggests the
  dashboard's per-step settings when that is all you need, asks before saving
  a step that writes as "Never asks", and says that a saved custom workflow
  stops receiving Forge's updates to that workflow.

### Added
- **Steps set to "Always asks" hold their writes until you approve a plan.**
  The agent shows you one write plan — what it will write, where, and a
  preview — and nothing is written until you approve it: tracker, docs and
  messaging writes, code-host connector writes, and file writes and deletions
  are held. Skip and Keep as draft complete the step with nothing written.
- **An answer must come from you.** The agent can post an answer to a
  question Forge asked only after you have replied, so it cannot approve a
  write plan on your behalf.
- **Recovery after a lost reply.** When Forge's reply does not arrive in full,
  `forge__get_workflow_state` restores the pending question, the active step
  and its write lock, or, when the reply that went missing was the run's last,
  reports that the run has ended and releases it. Until that re-sync, a step
  whose reply could not be read holds its writes.

### Fixed
- **Guidance names the right answer field.** A pending question's answer goes
  in the field it asks for (`user_answer` for a question), instead of always
  `gate_answer`.
- **Only Forge's own reply header changes the workflow state.** Findings or
  quoted text in a reply body can no longer pin a question, release the write
  lock or change the step's permissions.
- **Checkpoints for a linked session carry its work item.** Engineering-time
  checkpoints now name the work item the session was linked to.
- **Local workflow state lasts 12 hours idle, up from 4**, matching Forge's
  server.
- **The required-skill reminder names the real step.** It no longer suggests
  completing the workflow's name as if it were a step.

## [1.24.0] - 2026-09-16

Includes Forge plugin 1.24.0. Cursor's version matches Forge's again.

### Changed
- **The routing skill includes Forge's Codex question guidance.** Codex
  should not use its async question picker for Forge decisions, because that
  picker can close before the user answers; it asks with a blocking question
  or a numbered reply instead. The guidance applies only to Codex. Questions
  in Cursor work as before.

## [1.23.1] - 2026-09-14

Includes Forge plugin 1.23.0. Cursor ships it as 1.23.1 because this plugin
was already a version ahead at 1.22.2.

### Added
- **Visualization steps can save their own artifact file.** A step that
  produces an inline visual may write its `.html` or `.svg` backing file under
  `.cursor/artifacts/`, outside the workspace, without being granted general
  edit permission. Writes to repository or workspace paths (including through
  a link) and file deletion still need the step's edit permission.
- **Installed skills can be read during a workflow.** An exact, read-only
  `Get-Content` or `cat` of an installed skill's `SKILL.md` is allowed while a
  workflow runs, including while a question is pending. The command must name
  exactly one literal file with no chaining or redirection. Other terminal
  commands still follow the step's permissions.

### Changed
- **A recovered step is not announced twice.** Step markers now carry a
  stable per-step id. The agent shows a marker the first time it sees that id,
  and skips it when the same id comes back on a retry or recovery. If a
  recovery response is too long, the agent fetches the step instructions in
  ordered chunks instead of repeating the same fetch.
- **Session tracking choices stay with the user.** The end-of-session check
  now asks the agent only whether the session involved project work. How to
  track it (link, create, log, snooze or dismiss) is always asked of the user,
  and the agent can no longer postpone the offer on its own.

## [1.22.2] - 2026-09-12

### Fixed
- **Forge's hooks now work on Windows.** Cursor on Windows prefixes hook input
  with a byte-order mark, which the prompt, tool-tracking and stop hooks could
  not read, so they silently did nothing: a running workflow, a pending
  question and each step's allowed tools were never recorded, and the checks
  that depend on them had nothing to enforce. All of Forge's hooks now read
  that input, completing the Windows fix begun in 1.22.1.

## [1.22.1] - 2026-09-12

### Fixed
- **Forge's own tools stay available while a question is pending.** Cursor
  names MCP tools `MCP:<tool>`, which the checkpoint guard did not recognise,
  so recording the answer (`forge__update_state`) and leaving the workflow
  were blocked at the very checkpoint they resolve. MCP tools are now matched
  by their tool name, and read-only connector lookups, Cursor's question tool,
  directory listing and lint reads stay available too.
- **Step permissions apply to Cursor's tools.** Terminal commands (`Shell`)
  and typing into a running terminal count as shell actions and file deletion
  counts as an edit, so a step that does not allow them now blocks them. The
  short list of read-only inspection commands allowed at a checkpoint works
  with Cursor's terminal tool.
- **Blocks use Cursor's hook reply format.** A denial is returned as Cursor's
  `permission` / `user_message` reply, which is the text the agent is shown,
  and the guidance names Cursor's question tool.
- **The guard reads hook input on Windows.** Cursor on Windows prefixes hook
  input with a byte-order mark, which made the guard skip every check. The
  other Forge hooks do not read that input yet, so on Windows the workflow
  state these checks rely on is not recorded until they do.

## [1.22.0] - 2026-09-12

### Fixed
- **Simultaneous hook updates no longer overwrite each other.** Session-state
  writes are serialized and replaced atomically, so tool events that land at
  the same moment keep each other's workflow, checkpoint and counter updates,
  and an unreadable state file is left alone instead of being replaced with a
  blank session.
- **Checkpoint guidance names the answer field Forge expects.** When a tool is
  held back at a checkpoint, the guidance points at the response field Forge
  published for that question (defaulting to `gate_answer`) instead of always
  suggesting `user_answer`.

### Changed
- **Clearer fallback when no native question tool is available.** Bounded
  choices are shown as a numbered list to answer by number (comma-separated
  for multi-select). A submission acknowledgment is not treated as an answer,
  and an invalid or out-of-range number never becomes a choice or an approval.
- **Checkpoint enforcement is aligned with the other Forge plugins.** The guard
  emits the nested PreToolUse denial format, keeps tool discovery, waiting and
  task-coordination tools available while a decision is pending, and treats
  `Monitor` as a shell tool. Enforcement still depends on the hook contract
  Cursor applies to plugin hooks.

## [1.21.0] - 2026-09-11

### Fixed
- **A snoozed session stays quiet while a workflow is still running.** Asking
  to be reminded later no longer lets the session-tracking nudge interrupt a
  live run or a question that run is waiting on — the snooze now holds until
  the workflow has actually finished.
- **A run is only called finished when Forge says it is.** Progress text that
  merely looked like a completion line — including step counts quoted back
  inside wrapper logs — no longer ends the run early. A checkpoint or
  next-step marker always takes precedence, so a paused run keeps its hold
  until it genuinely advances.
- **Tool events from hosts that wrap calls are read reliably.** Wrapped or
  re-encoded tool calls are normalized before they touch session state, and
  an ambiguous one is ignored rather than recorded as something it was not.

### Changed
- Sub-agent results are surfaced more usefully. Work meant for you — the
  deliverables and findings a step designates — is shown in full, while the
  internal bookkeeping a sub-agent returns alongside it (workflow state,
  catalogs, next-step instructions) is no longer dumped into the conversation.
  Code and structured output are still shown whenever you asked for them or
  they are the material under review.

## [1.20.0] - 2026-09-10

### Fixed
- **Declining a question no longer strands the run.** A question you skip or
  dismiss now settles the way the step it belongs to defines, instead of
  being rejected as an invalid answer while the guidance forbade both
  re-asking it and picking a default for you. Only a question a step marks as
  genuinely required still refuses to move on, and it now says so plainly
  rather than asking again.
- **A dismissal means the same thing however Cursor reports it.** An empty
  answer and an explicit decline resolve identically, so the outcome no
  longer depends on which route the answer arrived by.
- **"Record TBD and move on" is gone.** Nothing converts a dismissal, a
  delivery failure, empty input or a preselected default into an answer or an
  approval — a timeout or transport error leaves the question genuinely
  unanswered instead of choosing a branch for you.

### Changed
- The workflow guard recognises the host's own question tools, so relaying a
  question is never blocked mid-step.
- The workflow tracker recognises the two additional checkpoint headers Forge
  can now return, so a paused run is tracked correctly.

## [1.19.0] - 2026-09-09

### Changed
- **Vague requests are asked what they should produce before anything is
  matched.** A request that names no outcome and no lifecycle verb ("help
  me with the roadmap") now gets one question — what should exist when the
  work is done — with options phrased as outcomes the catalog can deliver,
  never workflow ids. Clear requests ("review this PR", "plan the fix") skip
  it. The ask is reported as `routing_ask` with scope `outcome`.
- **A workflow fits only when it would deliver the named outcome.** One that
  would merely get you near it by a different route is a no-match, not a
  candidate, so a request nothing covers is no longer answered with a menu
  of adjacent workflows.
- **Org admins are offered "Build a custom workflow" on the same dialog as
  the candidates**, immediately before "None of these fit", instead of two
  dialogs later. At most two candidates are shown when both are present.
  Forge decides per caller whether the option appears; members never see
  it. When it was shown, the reported `routing_ask` carries
  `authoring_offered: true`.

## [1.18.0] - 2026-09-07

### Added
- **An independence check for steps whose job is to judge.** Tier asks
  whether a model is strong enough; it never asked whether the reviewer
  should be someone who has already seen the work. A reviewer who produced
  the artifact reads what they *meant* to write, and "I already hold the
  context" — normally a reason to stay inline — is the disqualification on
  a review step, not the qualification. Steps now carry an independence
  check above their delegation rules, covering judgments of your own
  conclusions as well as your own code. Where a fresh reviewer is not
  available the step still runs, but it is labelled as a self-review
  rather than passing as an independent one.
- **Splitting a step, rather than handing over all of it.** A judgment can
  now go to a fresh agent while the gate, the rendering, and the state
  hand-off stay with the parent — previously the whole step had to travel,
  which forced the sub-agent to relay the entire envelope back.

### Changed
- **Abandoning is no longer a way to end a run early.** When a post-step
  confirmation gate is pending it already offers **Stop here**, which ends
  the run, keeps everything produced, and records which steps did not run.
  That gate is now relayed to you instead of being pre-empted by a decision
  that the remaining steps looked unnecessary.

### Fixed
- **The description of what abandoning does was wrong.** It claimed to
  leave a stale flag behind that would haunt later prompts. Abandoning
  closes the run for good: the steps that had not run are recorded as not
  run, the audit trail records the abandonment, and nothing resumes it.

## [1.17.0] - 2026-09-04

### Changed
- **The mid-session tracking offer now waits until there is something to
  talk about.** It used to become eligible at the end of the very first
  turn, before anything was known about the session, which read as
  onboarding noise. It now holds back until the session has run 4 turns,
  accumulated 5 minutes of active work, or produced a commit — whichever
  comes first. Where the session log cannot be read, the gate degrades to
  turns only and never to wall-clock: a session left open for hours with a
  single turn has produced no signal.
- **The offer explains why it is appearing now**, quoting the same elapsed
  figures that made it eligible, and reading as prose rather than a
  template — "going for 1 turn", not "1 turns".

### Fixed
- **Turning the offer down is no longer permanent.** "Not now" and "stop
  asking" were previously the same event, so a single reflexive decline
  disabled tracking for the rest of the session — including at the moment
  it would have been useful. A soft decline now comes back later, and only
  an explicit opt-out is terminal. When the offer returns it says that you
  already declined once rather than repeating itself word for word.
- **A commit made during the very first turn now counts.** The baseline
  that commits are measured against is established when the session starts
  rather than when it ends, so work done before the first pause is no
  longer invisible.
- **Commits are detected from subdirectories and inside worktrees.** The
  repository lookup previously checked only the current directory, so a
  session started in a package or `src/` folder never saw a commit. It now
  walks up to the enclosing checkout, stopping at your home directory so a
  dotfiles repository is never mistaken for the project you are working in.

## [1.15.0] - 2026-08-25

### Changed
- **No functional change on Cursor.** This release changes how the
  must-display hook surfaces a workflow's progress marker, and Cursor does
  not ship that hook — on Cursor the marker has always been rendered by the
  assistant's own reply, which is exactly the behaviour this release moves
  the other platforms toward. The version is bumped to keep Forge's plugin
  releases aligned across platforms.

## [1.14.2] - 2026-08-08

### Fixed
- **The workflow-authoring guidance no longer refers to ShipToday's own
  internals.** Several passages named internal database tables, an internal
  issue key, and internal release-phase labels — none of which mean anything
  outside ShipToday's codebase. One was also simply wrong: the save-workflow
  warnings pointed at a field that does not exist in the
  payload you submit. Warnings now name the field you actually wrote
  (`workflow.steps.*`), and an empty SDLC-stage list is explained in plain
  terms rather than by naming an internal data-loading phase.

## [1.14.1] - 2026-08-07

### Fixed
- **Token capture no longer goes silently dark when session state is lost.**
  A long session could run its whole length recording nothing, even though the
  transcripts were complete the entire time — every capture path sat behind
  session state that had quietly been discarded. Two independent causes, both
  fixed: the state file was keyed on the working directory as well as the
  session, so touching a second repository mid-session re-keyed it and orphaned
  everything written so far (it now keys on the session alone); and staleness
  was measured from session start, so a session that simply ran longer than the
  expiry had its in-flight workflow state wiped mid-run (expiry now measures
  from the last write, which is what session-boundary detection actually means).
- **Usage stamping no longer inherits those failure modes.** Recording usage no
  longer requires a tracked-session flag to have survived in state — by the time
  that code runs a Forge conversation exists by construction, and everything the
  capture needs comes from the event itself.
- **Engineering-time checkpoints now work for organizations with observation
  disabled.** The checkpoint was gated behind a status those organizations never
  reach, so it never fired for them.

## [1.14.0] - 2026-07-31

### Added
- **Workflow authoring now proposes an SDLC stage for the workflow itself.**
  Forge already asked for a stage on each new skill; the workflow it belonged to
  had none, so the dashboard reconstructed one from the workflow name — which
  could never be right for a workflow you authored, because it is in no list of
  built-in names. A workflow you create now carries a real stage from the start,
  and shows its true badge, group and filter position instead of falling into
  "Other". The guidance is explicit that the stage follows the workflow's
  PURPOSE rather than a tally of its steps: scaffolding steps like handoff and
  session feedback appear in workflows of every kind, so counting them reliably
  mislabels the result.

## [1.13.1] - 2026-07-29

### Fixed
- **Progress markers are rendered again, unconditionally.** 1.13.0 told the
  routing skill to stand down whenever a display hook claimed to have shown a
  block already. On Claude's desktop client that claim was false — the hook's
  output lands in the transcript rather than on screen — so the preflight brief
  and every "Step N of M" marker vanished for a whole run. The rule is now the
  other way round: always render, because a duplicate is untidy while a missing
  marker leaves you with no view of the run at all. Cursor was never affected —
  it ships no `must-display` hook, and its routing skill already says the model
  is the only display channel here. This release carries the version bump only,
  so the plugin stays in step across platforms.

## [1.13.0] - 2026-07-28

### Changed
- **Progress markers are readable markdown instead of ASCII art.** The
  "what to expect" preflight brief and the per-step "Step N of M" marker were
  wrapped in a pair of 60-character `+====+` rules. Cursor renders markdown,
  so that showed up as literal punctuation — noise rather than structure. The
  marker is now a proper heading with the next/then trail beneath it, closed
  by a `---` break: bigger on screen, navigable by a screen reader, and a
  fraction of the size on the wire.
- **The routing skill now defers to a display hook when one exists.** On
  clients where Forge's `must-display` hook renders these blocks itself, it
  returns a notice saying so, and the skill is told not to render them a
  second time. Cursor ships no `must-display` hook, so nothing changes here in
  practice — the model remains the only display channel and continues to
  render the blocks itself, as it should.

## [1.12.0] - 2026-07-26

### Added
- **Must-display blocks are now an explicit contract.** Forge marks content
  meant for *you* — the "what to expect" preflight brief and the per-step
  "Step N of M" progress marker — by wrapping it in a
  `<<<FORGE_DISPLAY_VERBATIM>>>` relay envelope. The routing skill now
  documents that contract directly: render the block verbatim, before
  anything else in the turn, and never fold it into a delegated sub-agent
  prompt. A dogfooding run found these markers were being dropped silently,
  leaving no visible sign of how far a multi-step run had progressed.
- **`admin_only` visibility guidance for workflow authoring.** The workflow
  authoring skill now treats `admin_only` as an explicit either/or question
  rather than something to infer, and spells out how it differs from
  `default_roles` (a recommendation, not a restriction) and why omitting the
  field is not the same as sending `false`.

### Changed
- **Delegation now states who owns the content above the delimiter.**
  Everything above `---DELEGATE BELOW---` is addressed to the parent, not the
  sub-agent — previously only the *below*-delimiter half was described, which
  left must-display blocks belonging to nobody on a delegated step.

### Note for Cursor
Other Forge clients ship a `postToolUse` hook that surfaces must-display blocks
automatically as a backstop. Cursor's `postToolUse` has no user-visible output
channel — its output is agent-facing context — so that hook is intentionally
**not** included here. On Cursor the assistant rendering the block is the only
mechanism, which is why the guidance above is stated explicitly in the skill.

## [1.11.0] - 2026-07-18

### Added
- **Admission proposal — workflows are validated before they activate.** A
  post-classification `forge__start_workflow` call now returns a server-resolved
  workflow *proposal* instead of immediately creating an active conversation.
  The assistant compares the proposed entry step, missing inputs, configured
  path, and potential side effects against the full conversation before
  confirming with the returned `admission_token` and `start_confirmed: true`.
  When the proposal does not fit, nothing has started — so there is no workflow
  to abandon and no token is spent on a run the user did not want.

### Changed
- **Client-side catalog routing contract.** Forge now returns the enabled
  workflow catalog for the current user and organization and lets the client
  choose among it, rather than routing server-side. If one workflow clearly
  matches, the assistant re-calls with that explicit catalog workflow id and
  `classification_complete: true`; if several are plausible, it presents only
  the relevant catalog workflows and re-calls after the user picks. Inventing a
  workflow, surfacing a server-side skill id as an option, or setting
  `classification_complete: true` without an explicit `workflow` are all now
  explicitly disallowed.
- **Continuation boundary — Forge stays out of already-scoped coding work.**
  The assistant now reads the whole conversation, not just the latest sentence,
  to tell a new SDLC outcome from continuation of work already scoped. Applying
  review comments, resolving a merge conflict, editing known files, adding
  already-specified tests, and committing/pushing/updating a PR are handled
  normally without starting a workflow. A tracked work item key that appears
  only in earlier turns no longer pulls the request back into Forge — the
  distinction is the requested outcome: *review this PR* is workflow-shaped,
  *apply these review changes and update the PR* is coding continuation.
- **`follow_up` chaining generalized to every workflow.** Reading the
  `follow_up` object on completion was previously documented as a
  session-observer behaviour; status reports and observer outcomes now share
  one structured handoff contract, so any workflow that returns a non-null
  `follow_up` chains before the original request resumes.
- **Workflow authoring carries over observed friction instead of re-asking.**
  When a Forge run recap ends with a friction insight and the admin takes it up
  ("customize my workflow"), the authoring flow no longer asks its opening
  intake question — the insight already answered it. It states what it is
  carrying over so the inference is visible rather than silent, and proceeds.
  Absence of an insight is the ordinary case, never an error or a blocker.

## [1.10.0] - 2026-07-17

### Fixed
- **`workflow-tracker.cjs` — the session observer no longer re-nudges on every
  turn after a session is linked to an already-complete work item.** The hook
  derived the local tracking status only from its outcome map, which
  deliberately omits `linked`/`created` on the assumption that those always
  launch a follow-up workflow (which sets `active_workflow`). When the Link
  path sets `follow_up: null` — linking to an item that needs no further work —
  no workflow launches, so the status stayed `null` and `stop-observer.cjs`
  re-fired the tracking nudge on every subsequent stop. The hook now prefers
  the status the observer skill already declares in `final_session_state.status`,
  validated against the known set (`logged`, `linked`, `snoozed`, `dismissed`),
  and falls back to the outcome map only for older payloads that carry no
  `final_session_state`. The `ad_hoc`, `snoozed`, and `dismissed` outcomes are
  unchanged, and a bare `linked` with no declared final state still resolves to
  `null` as before.

### Changed
- **`forge-autopilot` — the documented model-routing example now names the
  GPT-5.6 family.** OpenAI shipped GPT-5.6 (Sol/Terra/Luna) on 2026-07-09 and
  Forge's tier map was retargeted to it, but the skill's illustrative
  `**Model Routing**` line still showed the superseded `gpt-5.4`. This updates
  the documented example only — tier selection, model recognition, and pricing
  are all resolved on the server, so the routing signal itself was already
  current.

## [1.9.0] - 2026-07-02

### Changed
- **`forge-workflow` skill — authored workflows now always close with a
  `session_feedback` step.** The workflow-authoring guidance instructs the
  AI author to append (or move) `session_feedback` to the final step and
  surface it in the proposal, so custom org/team workflows end with the same
  end-of-session recap every Forge default workflow uses. This release also
  brings the skill's team-scope wording (an org admin can target any team in
  the org) and the `example_invocation` `forge, ` wake-word guidance in line
  with the current Forge source.

## [1.8.0] - 2026-06-23

### Fixed
- **`workflow-guard.cjs` — `forge__abandon_workflow` now stamps
  `client_session_id` so the `__abandoned__` audit row joins its coding
  session.** When a workflow was abandoned, the audit row wrote
  `client_session_id = NULL`, which fragmented it off its coding session on the
  read side (`COALESCE(client_session_id, session_id)`) and stranded the step's
  time in the Token Intelligence drilldown's "no measured AI spend" footnote.
  The abandon branch now stamps the coding-session id (from the stop event's
  session id) regardless of whether a workflow step is active, mirroring the
  Claude Code source. **On Cursor this stays dormant** — the build emits no
  input rewrites (`SUPPORTS_UPDATED_INPUT = false`), so abandon rows keep the
  server's wall-clock fallback; the gated code is kept in sync so it lights up
  automatically if a future Cursor release supports input rewrites.

## [1.7.0] - 2026-06-21

### Fixed
- **`stop-observer.cjs` / `workflow-tracker.cjs` — a Forge step no longer
  stalls when a local skill runs mid-workflow.** When a workflow
  step invoked a local skill (e.g. a required security review) whose prompt
  said "reply with only its output", the model could end its turn without
  calling `forge__update_state`, leaving the step silently incomplete.
  `workflow-tracker.cjs` now arms a continuation backstop whenever a local
  skill runs while a workflow is active, and clears it on any
  `forge__update_state`. If the turn ends with the backstop still armed (and
  the session is not paused at a legitimate question/confirmation checkpoint),
  `stop-observer.cjs` blocks the stop **once** and directs the model to relay
  the skill's findings and call `forge__update_state` — a skill's "nothing
  else" instruction governs its output format, not the workflow turn boundary.
  The single-fire guard means it can never loop.

### Changed
- **`forge-autopilot` routing now recognizes architecture-mapping work.** The
  skill description was sharpened so requests to map or document system
  architecture, reconstruct an architecture estate, or build an architecture
  atlas route into Forge.

## [1.6.0] - 2026-06-18

### Fixed
- **`workflow-tracker.cjs` — the observer's classified SDLC stage is now
  persisted, so engineering-time checkpoints stop defaulting to "Other".** The
  session observer classifies each session's SDLC stage (e.g. design,
  implementation) once at observe time, but that value was only stamped on the
  single observation audit row — it was never written to the per-session state.
  `stop-observer.cjs` builds its periodic engineering-time checkpoint with
  `sdlc_stage` read from that state, defaulting to `other` when absent, so every
  checkpoint heartbeat fell back to "Other". Since checkpoints carry the bulk of
  a session's banked engineering time, the ShipToday dashboard's per-stage time
  charts attributed almost all of a session's time to "Other" even when it was
  classified otherwise. The tracker now persists the classified stage alongside
  the status it already writes (without letting a heartbeat's own `other`
  fallback clobber a previously persisted stage). Go-forward only; totals, the
  linked/unlinked split, and work-item lifecycle state are unchanged.

## [1.5.0] - 2026-06-17

### Fixed
- **`workflow-tracker.cjs` — the passive observer no longer fires during a
  workflow preflight prompt.** When `forge__start_workflow` returns a
  clarification prompt (disambiguation, team selection, key/name confirmation,
  recommendation, or intent classification) instead of starting a workflow,
  the response carries no `Conversation ID`. The tracker previously left the
  session looking untracked, so the next `stop` hook fired the session
  observer — stacking a "track this work?" nudge on top of the clarification
  the user was still answering. This was especially jarring on Cursor, which
  surfaces the `stop` hook's block reason to the user verbatim. The tracker
  now treats any `forge__start_workflow` response without a `Conversation ID`
  as a preflight and blocks the observer for that turn; the per-turn re-arm
  still lets it fire later if the user abandons the preflight.
- **`workflow-tracker.cjs` — the namespaced routing skill id is ignored in
  the local-skill audit.** The `forge-autopilot` ignore-guard compared the
  bare id only, so a namespaced form (`<namespace>:forge-autopilot`) slipped
  through and recorded the router itself into `skill_invocations`. The guard
  now compares the bare id after stripping any namespace prefix.

## [1.4.0] - 2026-06-15

### Changed
- **Model-routing guidance — delegate when it pays for itself, not
  reflexively.** The `forge-autopilot` routing skill now carries a per-step
  **Worth-it check**: when the remaining work is only replaying content
  already computed and stored in workflow state (a pre-computed post, no new
  generation), the step runs inline on the current model instead of
  delegating to another tier — spawning a separate agent for a pure replay
  just adds a round-trip. Genuine off-tier work still delegates up for
  stronger reasoning or down to save cost.

### Fixed
- **`forge__send_feedback` is never blocked mid-workflow.** The workflow
  guard now always allows the `forge__send_feedback` tool, so the in-workflow
  feedback step and the `forge-feedback` skill can deliver feedback even
  during a checkpoint or when a step's tool allowlist would otherwise gate it.
  Previously it was permitted only by the fail-open path for unknown tools,
  which broke the moment it was called mid-checkpoint.

## [1.3.0] - 2026-06-13

### Added
- **`forge-feedback` skill (new) — in-session feedback to the ShipToday
  team.** Lets the user send feedback from inside a Cursor session: the skill
  runs a short conversation to capture the feedback, gathers and **sanitizes**
  relevant session context, shows the exact payload for review, lets the user
  revise it, and sends only after explicit confirmation by calling the
  `forge__send_feedback` MCP tool. No feedback content is persisted. The
  delivery path is the shared Forge MCP feedback backend (the same one the
  dashboard feedback form uses). The Cursor build localizes the confirmation
  step to a structured user-input tool where available, matching the other
  Cursor skills.

## [1.2.0] - 2026-06-10

### Added
- **`token-usage.cjs` (new) — per-session token-capture adapters.**
  Shared library deriving a cumulative raw-component
  token snapshot (input / cache reads / cache creation / output, attributed
  per model) from a local AI-client session log. **On Cursor this always
  resolves to `null` by design:** Cursor exposes no per-session model token
  usage to plugin hooks (the only token-bearing payload, `preCompact`'s
  `context_tokens`, is context-window occupancy rather than billing usage,
  and Cursor staff describe the local `state.vscdb` `tokenCount` as
  best-effort and unreliable). Forge records no token rows for Cursor
  sessions rather than fabricating numbers — the ShipToday dashboard
  reports Cursor as not measured. The library ships so the other hooks stay
  source-identical and capture lights up automatically if a future Cursor
  release exposes usage.
- **`active-time.cjs` (new) — idle-excluded engineering time.** Sums
  gaps between session-log records, capping idle gaps at 5 minutes, so a
  long pause is not banked as engineering time. With no readable session
  log on Cursor it returns `null` and checkpoints keep the wall-clock
  delta — same behavior as before, now an explicit documented fallback.

### Changed
- **`stop-observer.cjs` — checkpoint directives now carry `token_usage`
  (when capturable — never on Cursor, see above) and `client_session_id`
  (when the `stop` event carries a session id), and bank idle-excluded
  active time where a session log exists.** On Cursor the engineering-time
  delta remains wall-clock.
- **`workflow-guard.cjs` — Cursor build never emits `preToolUse` input
  rewrites.** The Claude Code and Codex builds stamp token usage,
  `client_session_id`, and active `duration_ms` onto `forge__update_state`
  by rewriting the tool input (`hookSpecificOutput.updatedInput`). On
  Cursor there is nothing to stamp and `updatedInput` support in Cursor's
  hook protocol is unverified, so this build keeps the checkpoint and
  per-step permission enforcement and skips the rewrite path entirely
  (`SUPPORTS_UPDATED_INPUT = false`).
- **`workflow-guard.cjs` — MCP server-name prefix stripping now handles
  underscore-named servers** (e.g.
  `mcp__plugin_forge_forge__forge__update_state`), so Forge's own tools are
  always recognized as universally allowed instead of being denied
  mid-CHECKPOINT.
- **`workflow-tracker.cjs` / `session-state.cjs` — per-step activity
  boundary (`step_active_since`) and checkpoint-baseline advances on
  workflow completion/abandon**, preventing a tracked session's next
  checkpoint from re-banking the workflow's own span (anti-double-count).

## [1.1.7] - 2026-05-30

### Fixed
- **`stop-observer.cjs` — engineering-time checkpoints now fire on a
  wall-clock time floor, not turn count alone.** The `stop` hook
  previously banked elapsed engineering time only every
  `CHECKPOINT_INTERVAL` turns. Turns are a poor proxy for elapsed
  time: a handful of long research/implementation turns could leave a
  large un-banked gap (an unbroken 92.8-minute delta was observed in
  the wild). A checkpoint now fires when EITHER the turn interval OR a
  10-minute wall-clock floor (`TIME_FLOOR_MS`) is reached — whichever
  comes first. The checkpoint baseline advances at directive-emit time
  (not on the confirmed `forge__update_state` write), so consecutive
  deltas never overlap or double-count engineering time. Because Cursor
  exposes no model-driving session-end event, no final flush can be
  forced at exit; the residual un-banked tail on a clean exit is now
  bounded by the time floor rather than being effectively unbounded.

## [1.1.6] - 2026-05-28

### Changed
- **`stop-observer.cjs` — `FORGE OBSERVATION` directive trimmed to a
  concise form.** The `stop` hook previously emitted a
  ~30-line block enumerating the full SDLC activity taxonomy and a
  false-negative checklist. That taxonomy now lives server-side in the
  `session_observer` skill, so the hook carries only the short
  invoke/skip decision. This matters on Cursor in particular: Cursor
  surfaces the `stop` hook's block reason to the user verbatim, where
  the long block read as noise.

### Fixed
- **`workflow-tracker.cjs` — `observation_disabled` gate no longer maps
  to `logged`.** The 1.1.5 backstop routed the `observation_disabled`
  outcome (org-admin opted out of observation) through
  `OUTCOME_TO_STATUS` to `logged`. Marking a disabled org as `logged`
  made `stop-observer.cjs` treat the session as tracked and fire
  periodic engineering-time checkpoints for it. The gate is now
  detected separately — keyed off the `observation_disabled` outcome
  rather than its event type — and maps to no tracking status. Its only
  effect is pinning the per-session `forge_observation_enabled: false`
  cache flag so subsequent Stops short-circuit without an MCP
  round-trip.

## [1.1.5] - 2026-05-28

### Added
- **`session-state.cjs` — per-session observation gate cache.**
  A new `forge_observation_enabled` field stores the org-admin's
  observation toggle for the session. When `false`, `stop-observer.cjs`
  short-circuits silently on subsequent Stops so the observer doesn't
  re-invoke `session_observer` — zero MCP round-trips for the steady
  state. Field name is shared verbatim with the Cursor stop-observer
  for parity.
- **`stop-observer.cjs` — Step 3b gate.** Reads the new
  `forge_observation_enabled` cache flag before the snoozed-session
  re-fire path. Exits silently when the admin has opted out of
  observation for the org. Placed AFTER the linked/logged checkpoint
  branch so engineering-time tracking on already-tracked sessions
  continues independently of the observation toggle.
- **`workflow-tracker.cjs` — `observation_disabled` outcome backstop.**
  The `OUTCOME_TO_STATUS` map now recognises the
  `observation_disabled` outcome (org-admin gate fired),
  maps it to `logged`, and pins the per-session
  `forge_observation_enabled: false` cache flag so the
  stop-observer Step 3b read can short-circuit subsequent Stops
  without an MCP round-trip. Backstop for the documented
  gated-payload state write — if the AI parent forgets, this hook
  makes the steady-state still cheap.

### Changed
- **`forge-autopilot` skill — envelope detection accepts envelopes
  without `bytes=N`.** The parser now accepts the envelope on
  **sentinels + token** alone. When `bytes=N` is absent (a common
  smaller-model paraphrase mode — the agent keeps the sentinel shape
  but drops the byte count as "boring metadata"), trust the envelope
  without a state fetch. The fetch fallback still fires on missing /
  restructured sentinels or on a declared-bytes mismatch.

## [1.1.4] - 2026-05-26

### Added
- **`forge-autopilot` skill — envelope detection for sub-agent
  returns.** The orchestrator now wraps next-step instructions in a
  `<<<FORGE_NEXT_STEP token="…" bytes=N>>>` … `<<<END FORGE_NEXT_STEP>>>`
  envelope. After every sub-agent return, the parent agent scans for
  the envelope (presence + byte-length match) and falls through to
  `forge__get_workflow_state(conversation_id)` if it's missing or
  truncated. The state fetch is the designed recovery channel —
  read-only, owner-checked, and idempotent — and preserves any
  `display_text` the sub-agent populated as a `## Findings` block.
- **`forge-workflow` skill — `display_text` findings preservation
  guidance.** When drafting a custom skill's `instructions`, the skill
  now teaches admins to populate `display_text` whenever the skill
  produces analytical output before pausing (Pattern A: pre-gate
  payload; Pattern B: `needs_input` payload). The orchestrator caps
  `display_text` at 8 KB and surfaces it above the CHECKPOINT body so
  findings survive the sub-agent boundary.
- **`forge-workflow` skill — Step 9a soft warnings on save.** When
  `forge__save_workflow` returns a `warnings: [...]` array, the skill
  surfaces each entry inline with the success message. The first
  warning code, `missing_display_text_guidance`, flags custom-skill
  instructions that emit `needs_input` without mentioning
  `display_text`.

### Changed
- **`workflow-guard.cjs` — `forge__get_workflow_state` added to the
  universal allowlist.** The read-only recovery channel is safe to
  call mid-CHECKPOINT, so the workflow guard no longer denies it.

## [1.1.3] - 2026-05-25

### Changed
- **`forge-autopilot` skill — sub-agent step-token relay now requires
  verbatim response forwarding.** When a step is delegated to a sub-agent,
  the orchestrator's `forge__update_state` response (carrying the new
  `step_token` and the next step's instructions) is delivered to the
  sub-agent, not the parent. The sub-agent MUST return that response
  verbatim so the parent can extract the new token before its next
  `forge__update_state` call — a summarized relay leaves the parent
  with a stale token and the next call fails with a token-mismatch
  error. The guidance applies to Cursor sub-agent delegation as well
  as to Claude Code's Agent tool and Codex's `spawn_agent`.
- **`forge-workflow` skill — team-scope error code renamed.** The
  `team_membership_required` error code (caller not a member of the
  target team) has been replaced with `team_not_in_org` (target team
  belongs to a different organization). This broadens admin
  authority over team-scoped workflow overrides so org admins can
  manage any team in their own org, regardless of personal team
  membership. The error tables in both the Create path and Delete
  path now reflect the new code.

## [1.1.2] - 2026-05-23

### Changed
- **`forge-autopilot` skill — local-skill detection broadened to a
  relevance-based filter.** Clients now declare every locally available skill
  that is relevant to product development or the SDLC (brainstorming,
  planning, code review, debugging, etc.), not only project-specific ones. A
  Forge workflow step that declares a general-purpose skill via
  `required_local_skills` no longer comes back with
  `required_local_skills_missing`.
- **`forge-autopilot` skill — model routing guidance is now
  environment-aware.** The model-routing section now reads the
  `guidance=claude_code_model_map | codex_model_map | model_agnostic_tier`
  signal from the orchestrator and picks the matching tool-available model
  rather than hard-coding a specific model family.

## [1.1.1] - 2026-05-21

### Fixed
- **Passive observation now scopes per conversation on Cursor.** The session
  hooks keyed observer/workflow state by workspace alone, so dismissing,
  snoozing, or linking observation in one chat suppressed the `stop` hook for
  every other chat in the same workspace until the 4-hour TTL reset. The hooks
  now derive the state key from `event.session_id || event.conversation_id`,
  and Cursor supplies `conversation_id`, so each chat is tracked independently.

## [1.1.0] - 2026-05-21

Version alignment with the Forge 1.1.0 plugin release. No Cursor-facing
functional changes.

### Changed
- Session-state hooks refactored onto the upstream `forSession()` accessor
  (per-session workflow isolation). Cursor hook events carry no session id,
  so workflow state stays scoped per workspace exactly as before.

## [1.0.1] - 2026-05-21

Initial public release.

### Added
- **Forge MCP server** (`mcp.json`) connecting to the hosted Forge orchestration
  engine at `https://teams.shiptoday.ai/mcp`. Exposes `forge__start_workflow`,
  `forge__update_state`, `forge__abandon_workflow`, `forge__get_workflow`,
  `forge__save_workflow`, `forge__delete_workflow`, and
  `forge__list_skills_catalog`.
- **`forge-autopilot` skill** that detects product-development intent (feature
  requests, bug reports, PR reviews, story breakdowns, status checks, and
  tracked work-item keys like `PROJ-123`) and routes the request to the right
  Forge workflow.
- **`forge-workflow` skill** for organization admins to author new Forge
  workflows or delete existing org- or team-scoped overrides conversationally.
- **Lifecycle hooks** (`hooks/hooks.json`) coordinating session state:
  `beforeSubmitPrompt`, `stop`, `preToolUse`, and `postToolUse`.
- Plugin marketplace metadata and logo for the Cursor Marketplace listing.

### Known limitations
- Cursor's `beforeSubmitPrompt` hook can block a prompt but cannot inject
  advisory context, so `prompt-router.cjs` routing nudges are inert on Cursor;
  routing relies on `forge-autopilot` skill auto-discovery instead.
