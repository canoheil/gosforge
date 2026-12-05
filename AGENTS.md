# AGENTS.md — Operating rules for Gosforge

This file is the contract for every AI agent and human contributor working on
Gosforge. Read it before changing anything. If a rule here conflicts with a
task instruction, stop and escalate in the task's report rather than silently
choosing one.

## 1. Project identity

**Gosforge** is a 2D game engine written in the [Goose programming
language](https://github.com/aardappel/goose).

Goals, in priority order:

1. Prove a stable, deterministic 2D game loop on top of Goose's low-level
   `gfx` package.
2. Provide a small, ownable engine surface: window/frame lifecycle, 2D
   renderer, input, resources, scenes, entities, 2D collision, animation,
   audio, asset loading, tooling.
3. Stay inside Goose's documented semantics instead of importing assumptions
   from other engines or languages.
4. Keep the engine reproducible: pinned Goose commit, pinned native package
   refs, documented build commands.

Non-goals for the current phase: 3D rendering, networked multiplayer,
scripting/plugin hot-reload, editor GUIs, console targets, engine-as-a-service.
See `ROADMAP.md` for the only authoritative milestone list.

## 2. Source-of-truth order

When documents disagree, trust them in this order:

1. `docs/research/goose/` — verified facts about the Goose language and its
   library, pinned to one upstream commit. **Primary language reference.**
2. `docs/decisions/` — decisions actually recorded for this project.
3. `ROADMAP.md` — what is planned and in what order.
4. `STATUS.md` — what is actually done right now.
5. `docs/architecture/` — proposals that are not yet validated.
6. Any other file.

`STATUS.md` is the only file that claims current progress. Never infer
progress from a roadmap entry.

## 3. Non-negotiable engineering rules

### 3.1 No invented Goose syntax or APIs

- Do not write Goose code by analogy with Rust, C, Zig, or Go. Obey
  `docs/research/goose/language-syntax.md`, `type-system.md`, and
  `memory-model.md`.
- If an API, language feature, or library function is not present in the
  research documents, it is **UNKNOWN**. Do not assume it exists. Either
  verify it against the pinned Goose sources/toolchain and record the evidence,
  or design around it.
- Clearly label statements as **Fact** (cited from research), **Inference**
  (our design reasoning), or **UNKNOWN** (not established).
- Never claim a documented omission is a bug: the research notes omissions
  explicitly where the Goose docs state them.

### 3.2 Respect the memory model

- There is no general heap: no `malloc`, GC, refcounting, or destructors.
  Values live on compiler-assigned data stacks and are reclaimed at scope exit.
- Prefer fixed-size, inline, preallocated data for hot paths: fixed arrays,
  `slot_pool`, `slice_pool`, caller-owned scratch.
- Use `T[>..]` builders only while growing; finish into a frozen type when the
  shape is final.
- Never index an array of variable-size elements; iterate it, or keep a
  parallel index/reference array.
- Growable/resizable values are bound by reference unless explicitly copied;
  use `copy(x)` when an independent value is required.
- Pool `free` does not end a lifetime. Old references stay memory-safe but may
  observe replaced contents. Treat stale handles as a program bug and add
  generation checks for externally visible handles.

### 3.3 Respect the concurrency model

- Workers share no managed memory. Only **flat values** cross typed queues; no
  references, slices, GPU handles, or scene objects.
- Do not design lock-based or shared-state concurrency. There are no Goose
  atomics or locks.
- `audio`, `physics`, and `ui` are documented main-thread APIs. Treat `gfx` as
  main-thread too until a targeted test proves otherwise (`gfx` thread rules
  are UNKNOWN in the research).
- Threaded programs require `goose build`; `goose run` (TinyCC) cannot host
  threads.

### 3.4 Do not assume unsupported facilities

Not documented as available, therefore UNKNOWN until verified: 2D physics
library, sprite batcher, tilemap renderer, scene graph, animation system,
audio-file decoding, networking, subprocesses, separate compilation,
Goose shared-code libraries, gameplay hot-reload, runtime function pointers,
escaping closures.

Do not plan a feature that depends on one of these without first recording an
ADR and a validation task.

## 4. Documentation-first workflow

Every unit of work follows this order. Do not skip a step because the change
"looks obvious".

1. **Check the research.** Confirm the Goose facilities the change relies on.
2. **Decide.** If the change locks in an architectural choice, write an ADR in
   `docs/decisions/` first.
3. **Plan.** If the change adds scope, update the relevant `ROADMAP.md`
   milestone description or acceptance criteria.
4. **Implement the smallest verifiable slice.**
5. **Verify** with recorded commands (see §6).
6. **Update `STATUS.md`** with evidence.

Conventions:

- One milestone task per commit series; keep unrelated work out.
- Documentation changes and code changes that alter documented behavior land
  together.
- Designs that are not yet experimentally validated belong in
  `docs/architecture/` and are labelled **Proposal**, never as settled fact.

## 5. Code organization conventions (proposal, not yet validated)

No engine source exists yet. This layout is the starting proposal; change it
only via an ADR once M0 proves it works with Goose's import rules.

```
src/
  engine/            # importable engine modules (Goose)
    app.goose        # program entry helper, frame orchestration
    time.goose       # fixed-step clock, delta clamping
    render/          # 2D renderer: camera, ortho, batches, textures
    input/           # keyboard/mouse/gamepad state + action mapping
    resource/        # handle registries, generations, lifetimes
    scene/           # scene stack, transitions
    entity/          # entity/component storage
    physics2d/       # 2D collision and response
    anim/            # sprite animation
    audio/           # wrapper over the `audio` package
    assets/          # loaders, atlases, manifest
  platform/          # native C interop, sidecars, link config
tests/               # executable Goose test programs + runner scripts
examples/            # runnable sample games, one per capability
assets/              # source art/audio, with provenance notes
tools/               # build/CI/format scripts
docs/                # research, architecture, decisions, milestones
```

Rules:

- Goose resolves `import a.b.c;` to `a/b/c.goose` from the package root
  (research: `modules-and-packages.md`). Keep directory names valid
  identifiers and lowercase; the repository is case-insensitive.
- Modules are layered; a lower layer must never import a higher layer.
- Engine modules must not import `examples/` or `tests/`.
- Keep native C / `extern fn` boundaries narrow and isolated under
  `src/platform/`. Document the ownership and thread rule of every such
  boundary in the module header comment.
- Prefer one concern per file. Avoid "utils.goose" dumping grounds.
- Every module file starts with a short comment: purpose, layer, thread
  affinity, and which research document justifies its API usage.

## 6. Testing requirements

- `goose check` must pass on the whole program before every commit that
  touches `.goose` files.
- `goose build` must pass for anything that uses threads or ships; `goose run`
  results do not count as build verification.
- Every milestone acceptance criterion needs a **reproducible command** whose
  output can be pasted into `STATUS.md` or the task report.
- Prefer deterministic verification: fixed timestep, seeded RNG
  (`std` RNG), explicit frame counts, headless mode where available.
- Behaviour that cannot be asserted yet (window pixels, audio output) needs a
  documented manual check plus the closest automated proxy (e.g. frame count,
  resource state, no-error assertions).
- Do not delete or weaken a passing test to make a change land. If a test is
  wrong, fix the test and say why in the commit.
- A test framework is **UNKNOWN** in the research. Until one is chosen and
  recorded in an ADR, tests are standalone Goose programs using `assert`,
  driven by `tools/test.sh`, and they exit non-zero on failure.

## 7. Git and commit conventions

- Repository: `github.com/canoheil/gosforge`, default branch `main`.
- Work in small commits that each leave the tree buildable.
- Conventional Commits, imperative subject, ≤ 72 chars:
  `docs: record M0.1 toolchain evidence`
  `feat(render): add ortho camera projection`
  `fix(input): drop keys held across focus loss`
  `test(physics2d): cover swept AABB edge cases`
  `chore(build): pin goose commit in .goose-version`
  `refactor:`, `perf:`, `ci:` as needed.
- Commit body: why, and the verification commands actually run.
- Branch naming: `mission/NN-short-name`, `feat/short-name`,
  `fix/short-name`, `docs/short-name`.
- Never commit: generated C, compiled executables, `.debug.json`,
  `GOOSE_HOME` caches, editor state, or secrets. Large binary assets require an
  explicit note in the commit and a size rationale.
- Never rewrite shared history or force-push `main`.
- Tag releases only when `STATUS.md` shows the milestone gate as passed.

## 8. Updating project status

`STATUS.md` is a living snapshot, not a changelog. Rules:

- Keep it under ~100 lines. Move detail into `docs/milestones/`.
- Every progress claim carries evidence: command, date, output summary.
- Update these fields only when they change: phase, completed work, in
  progress, blockers, risks, last verified build/test, next task.
- Never mark a roadmap milestone complete from here; update the milestone's
  status in `ROADMAP.md` in the same commit.
- When a blocker is resolved, remove it and record what unblocked it in the
  commit message.
- "Last verified build/test" must state exactly what was executed. If nothing
  was executed, say `none since <date>`.

## 9. Recording architectural decisions

- One decision per file in `docs/decisions/`, named
  `NNNN-short-kebab-title.md`, numbered sequentially, never reused.
- Required sections: Context, Decision, Alternatives, Consequences, Status.
- Status is one of `Proposed`, `Accepted`, `Superseded by NNNN`, `Rejected`.
- Only record decisions that have actually been made. If a choice is still
  open, write it in `docs/architecture/` under "Open questions" instead.
- A decision that has not been experimentally validated may be `Accepted` only
  for process/scope choices; technical choices start as `Proposed` and become
  `Accepted` when the validating milestone task passes.
- Superseding an ADR means writing a new one; edit the old file only to change
  its Status line and add a pointer.
- Use `docs/decisions/template.md` as the skeleton.

## 10. Definition of Done

A task is done only when all hold:

1. It matches a task/milestone in `ROADMAP.md` (or is a documented bug fix).
2. `goose check` passes; `goose build` passes if the change is build-relevant.
3. New behaviour has a test or a documented manual verification.
4. Any new architectural commitment has an ADR.
5. `STATUS.md` and the milestone row in `ROADMAP.md` reflect reality.
6. The commit message states the verification commands run.
7. No new UNKNOWN was silently converted into an assumption.

## 11. Escalation protocol

Stop and report instead of guessing when:

- a required Goose API is not in the research docs;
- the research contradicts the task brief;
- a milestone cannot meet its acceptance criteria without changing an ADR;
- the toolchain is unavailable or produces environment-specific failures;
- a change would delete or rewrite existing research.

Report format: what was attempted, exact command, observed output, which
document is wrong or missing, and the smallest decision the human needs to make.

## 12. Where things live

| Path | Purpose |
|---|---|
| `README.md` | Public introduction and honest status |
| `AGENTS.md` | This contract |
| `ROADMAP.md` | Milestones, dependencies, acceptance criteria, status |
| `STATUS.md` | Current state, blockers, next task |
| `docs/research/goose/` | Verified Goose facts (pinned upstream commit) |
| `docs/architecture/` | Proposals, module map, open questions |
| `docs/decisions/` | ADRs and template |
| `docs/milestones/` | Detailed task breakdowns per milestone |