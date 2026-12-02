# Ollija

# Ollija (올리자) in Korean dev-speak means, "Let's deploy!"

Ollija is a small command-line tool (a program run by typing commands) that helps developers and
coding agents follow the same written plan while changing a software project. It connects each Git
branch (a separate line of work) to one Markdown plan and checks that the plan still belongs to the
work being done. 

Ollija is an early public alpha. It maintains planning guidance; it does not commit, push, deploy,
remove worktrees, or run a persistent service.

## Executive Summary

### Why it exists

Software teams increasingly combine human developers with coding agents, but the instructions that
govern a change are often scattered across chat, planning documents, branches, worktrees, and
deployment notes. That fragmentation creates practical ambiguity: two participants may choose
different plans, an agent may follow stale guidance, or a workflow may infer release authority that
the owner never granted.

Ollija creates one durable coordination point inside the repository. It binds each named Git branch
to one Markdown implementation plan, renders project-specific guidance into a clearly bounded part
of that plan, and verifies that the plan, branch, worktree, and tracked contract still agree before
another workflow changes the repository. Developers and coding agents invoke the same
Command-Line Interface (CLI: a program operated through typed shell commands), so neither side has
a separate or privileged source of instructions.

### Where it fits

Ollija is the plan-guidance layer between product intent and the systems that implement and deliver
software. It supplements planning tools, coding agents, Git, Continuous Integration (CI: automated
checks run against proposed changes), and deployment systems. It does not replace or operate any of
them.

The following American Standard Code for Information Interchange (ASCII) taxonomy shows that
placement:

```text
Software-delivery ecosystem
|
+-- Intent and planning
|   +-- Product requirements and owner decisions
|   +-- Architecture notes and implementation plans
|   `-- Explicit delivery scope and exceptions
|
+-- Ollija: deterministic plan-guidance layer
|   +-- Tracked project contract
|   +-- One named branch -> one Markdown plan
|   +-- Replaceable generated guidance
|   +-- Shared developer and coding-agent entry point
|   `-- Read-only freshness and consistency check
|
+-- Implementation workflow
|   +-- Developers and coding agents
|   +-- Source code and Git worktrees
|   `-- Project-owned tests and review
|
`-- Owner-controlled delivery
    +-- CI and staging
    +-- Merge and deployment
    `-- Monitoring, rollback, and worktree cleanup
```

The consuming repository owns the contract and plan. Ollija reads local Git facts, selects or
creates the branch-matched plan, and updates only its generated marker-bounded section. The parent
workflow remains responsible for implementation, tests, commits, pushes, deployment, and any
guarded cleanup.

### Brief history and evolution

Ollija began as a project-specific delivery-plan annotator within a larger application repository.
An earlier stateful release engine was retired, leaving a smaller stateless core focused on plan
selection, deterministic guidance, and pre-mutation checks. That core was then extracted into a
standalone Python package with neutral project assets, clean repository history, and no dependency
on the original application's services or data.

The first public release added project initialization and a portable agent skill. New adopters can
now create a strict plan-only contract with `ollija init`; existing advanced delivery contracts
remain supported without making deployment policy a default.

### What it replaces and what it supplements

Ollija replaces:

- ad hoc branch-to-plan lookup performed independently by each person or agent;
- duplicated or competing implementation plans for the same branch;
- hand-maintained instruction blocks that silently drift from project configuration;
- informal checks for whether guidance still matches the active branch and worktree; and
- the assumption that an agent-specific prompt should carry hidden release authority.

Ollija supplements:

- product and engineering plans by keeping generated execution guidance beside human intent;
- coding-agent skills by giving different agent systems one deterministic command and contract;
- Git branches and linked worktrees by making their relationship to a plan explicit;
- CI and review by providing a read-only check before mutations begin; and
- deployment workflows by recording owner-selected targets and guarded instructions without
  executing them.

### Strategic value

For an engineering organization, Ollija is a small interoperability layer for human-and-agent
delivery. It reduces coordination errors without introducing a hosted control plane, proprietary
agent runtime, database, or background service. Because its contract is tracked with the code and
its output is deterministic, teams can review changes to delivery guidance through ordinary source
control and reproduce the same result across machines and agent products.

The immediate value is fewer stale-plan, wrong-branch, and accidental-authority mistakes. The
longer-term value is a common planning boundary across a portfolio of repositories: each product
can retain its own stack and delivery process while exposing the same small, auditable interface to
developers and coding agents.

## Requirements

- Python 3.11 or newer
- Git
- A POSIX system

Windows is not currently supported because Ollija uses `fcntl` file locking, a shell hook, and Git
worktree conventions.

## Install

Install Ollija directly from GitHub as an isolated command:

```sh
uv tool install git+https://github.com/allenwlee/ollija.git
ollija --help
```

Upgrade an existing installation with:

```sh
uv tool upgrade ollija
```

## Quick start

Run initialization from a named branch in the repository that will use Ollija:

```sh
cd /path/to/project
ollija init --test-command "python -m pytest"
```

Initialization derives the repository host and slug from `origin`, then creates:

- `.ollija/project.yaml`, using the strict `plan-only` profile;
- `.ollija/templates/plan-guide.md`;
- `docs/plans`, unless another repository-relative location is selected; and
- the packaged neutral Ollija skill under `~/.agents/skills/ollija`.

The operation is idempotent. It does not overwrite an existing project contract, consumer-owned
skill, or conflicting template. Use `--no-install-agent-skill` if you want only the project files,
or `--skills-directory` to select another shared skill root.

Look up the active branch's plan without creating or refreshing a file:

```sh
ollija annotate-plan --find
```

The result is `found`, `disabled`, or `missing`. A small change can proceed without a
written plan. When a written plan is requested, create or refresh it:

```sh
ollija annotate-plan
```

The command prints structured JSON. Continue with the exact `plan_path` it returns rather than
creating another plan for the same branch. After editing the plan, refresh its generated guide:

```sh
ollija annotate-plan path/to/returned-plan.md
```

Before another workflow commits, pushes, or deploys, verify the guide without changing files:

```sh
ollija annotate-plan path/to/returned-plan.md --check
```

### Working from a pinned roadmap

Keep the workstream's numbered items and their acceptance criteria in one parent plan.
A child plan can record the exact item it serves:

```sh
ollija annotate-plan --roadmap-item 'docs/plans/launch.md#item-3'
```

Use a repository-relative Markdown path and the item's anchor. Keep a stable anchor in the
parent, for example `<a id="item-3"></a>`. The pointer appears in child frontmatter and in
lookup results. It can refer to a roadmap still on its own branch. Ollija records the pointer
without checking out or updating the parent. Record local proof against the item and keep
the overall acceptance decision in the parent.

New guides sit at the foot of the plan. Explicitly refreshing an older plan moves its
generated block there and preserves the surrounding human text, including exceptions.
Newly initialized projects get a short guide with a link to their shared configuration.
Existing projects keep their own templates. Delivery projects can adopt the compact example
template and its companion `examples/project/.ollija/delivery.md` runbook together.

## Configuration

`docs/plans` is a default, not a hardcoded location. Configure another repository-relative
directory during initialization:

```sh
ollija init \
  --plans-directory plans \
  --test-command "python -m pytest" \
  --test-command "python -m ruff check ."
```

If `origin` does not expose a parseable HTTPS or SSH repository identity, pass both
`--canonical-host` and `--repository-slug`.

Keep `.ollija/project.yaml` and its template tracked so developers and agents use the same
contract. Plan-only contracts derive the repository root from their own location and remain valid
after a checkout is cloned or moved. Schema version 1 is strict at every mapping level.

### Delivery-profile compatibility

Existing version-one contracts without a `profile` field remain delivery contracts. They retain
their explicit staging and production branches, environments, worktree policy, test commands, and
failure routes. The complete contract under `examples/project/.ollija` is a reference for this
advanced profile; initialization deliberately does not invent deployment policy.

## Optional linked-worktree hook

The example hook reports the existing plan for a named linked worktree. Checkout remains
read-only even when the branch has no plan or its guide needs refreshing:

```sh
chmod +x .ollija/hooks/post-checkout
git config core.hooksPath .ollija/hooks
```

The hook invokes the installed `ollija` command. It skips primary and detached checkouts and
uses the contract and template from the active revision. An upgraded CLI also treats the
previous example hook's `OLLIJA_HOOK_NONBLOCKING_LOCK=1` invocation as a read-only lookup.

## Trust and safety

Treat `.ollija/project.yaml`, its referenced template, and configured test commands as
repository-controlled executable guidance. Review changes to them with the same care as code
before following a generated plan.

Ollija safely loads YAML, constrains project-relative paths, quotes Git arguments in generated
delivery commands, uses exclusive creation for new plans, and replaces existing plans atomically.
The CLI itself does not execute configured test or delivery commands.

Report suspected vulnerabilities through GitHub's private vulnerability reporting rather than a
public issue. See [SECURITY.md](SECURITY.md) for the supported-version and response policy.

## Owner-selected delivery routes

For advanced delivery contracts, production is the destination and the route is a separate
plan choice. Existing plans keep staged, branch-based delivery. Explicit owner choices can
select `delivery_route: direct` for production or `staging_transport: commit` for staging
without moving its shared branch. Record `delivery_route_selected_by_user: true`; direct
production also requires the existing production authorization fields. Direct delivery must
omit `staging_transport`. The parent checks shared-service occupancy and deployed identity.

`ollija annotate-plan PLAN --delivery-target production --delivery-selected-by-user
--delivery-route direct --delivery-route-selected-by-user` records a direct route. These are
one command's arguments. Reannotation preserves the choice.

To opt out, keep `ollija: {enabled: false, branch: your-branch}` in frontmatter and remove the
old guide. Annotation, `--check`, and discovery leave disabled plans untouched. A branch
identity remains necessary so checkout hooks cannot create a replacement plan. Re-enabling
requires restoring managed metadata. Owner exceptions never become automatic test passes.

After upgrading the command, run `ollija init` in an existing consumer to refresh its managed
agent skill. Initialization preserves existing project contracts and refuses conflicting local
skill edits; reconcile those edits rather than overwriting them. The packaged skill and example
copy are tested for parity.

## Development

```sh
git clone https://github.com/allenwlee/ollija.git
cd ollija
python -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[dev]'
python -m pytest
python -m ruff check .
python -m build
```

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

Ollija is released under the [0BSD license](LICENSE), which permits use, modification, and
distribution for any purpose without an attribution requirement.
