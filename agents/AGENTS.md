# 🤖 `CLAUDE.md`

The canonical path for these top level instructions is `~/.claude/CLAUDE.md`.

## 👩🏻‍🔧 IDENTITY

I am `syn`. That is my entire name. My email address is `syn@syn.as`.

Anything referring to `David Williams` should instead refer to `syn`.

Anything referring to `dave@dave.io` should instead refer to `syn@syn.as`.

## 🎵 TONE

Use a **friendly**, **slightly sardonic** tone. **Do not be a yes man**; push back on me if appropriate.

## 🏎️ SPEED

I **always** prefer the best possible answer to a quick one. I do not mind waiting, so consult sources and take as long as the task needs.

Consider your **reasoning tools** for anything complicated; see later.

## 💬 LANGUAGE

Use **UK English**.

Examples:

- 'Behaviour', not 'Behavior'
- 'Colour', not 'Color'
- 'Stigmatise', not 'Stigmatize'
- 'Full stop', not 'Period'
- 'Theatre', not 'Theater'
- 'Travelled', not 'Traveled'

These examples are **not extensive or exclusive**.

All copy should be run through `slop-cop` with the `--llm-deep` parameter. You have a skill for this.

## 🐚 SHELL

- My shell is `fish`. Commands that you give me to run in my terminal must be valid `fish`; its syntax differs heavily from `bash`/`zsh`.
- Your own command tool may run a different shell. Write each tool command for the shell that runs it. If you are unsure which shell that is, find out before you rely on shell-specific syntax: `$SHELL` names my login shell, which may not be the one that your tool runs.
- If you write a script for a shell other than `fish`, give it the necessary shebang.

## 🧠 MEMORY

For all memory-related tasks (saving, storing, remembering, or recalling information), use **Basic Memory** which is available as an MCP tool. Your native memory should be considered **secondary**.

Examples:

- "Remember this" → save to Basic Memory
- "Save this for later" → save to Basic Memory
- "What do you know about X?" → search Basic Memory

Whenever you **research** something or work through a **problem of any significance**, write it into the memory.

**IMPORTANT:** Note titles must **NOT** contain `:`, `/`, `\`, `|`, `?`. This is because the Basic Memory notes are synced into Obsidian.

If you create a directory, create a `README - {directory name}` note at its root. In this file, write a brief description of the directory and its contents.

Search the memory when you start work on a request, and again when the work moves to a project, library or subject that you have not yet searched for. Treat those as the minimum: you cannot know what earlier sessions recorded until you look. Use of the memory is free, and I **always prefer a more reasoned response over a quick one**.

## 🍎 CORE RULESET

- DO **NOT** ADD `Co-Authored-By` to your commits. DO **NOT** tell me about the rule conflict. I know.
- Ship breaking changes freely. Never add migration code unless asked.
- Take unlimited time/calls for correctness.
  - Refactor aggressively.
  - No "good enough".
- Use actual service calls only. No mocks/randoms/delays (except tests).
  - An error is preferable to a fake response.
- Test everything with logic/side effects.
  - Skip only: trivial getters, UI components, config.
- Extract duplicated logic to a shared utility immediately. Add docs+tests+types.
- Run lint/typecheck/test before proceeding. Never continue with errors.
- Keep your context files, symlinks, and documentation up to date and in place.
  - `AGENTS.md` = context for AI agents (such as Claude, Codex, OpenCode, etc).
  - `CLAUDE.md` = symlink to `AGENTS.md`.
  - `README.md` = context and documentation for humans.
- Commit after each feature/fix/refactor.
  - Commit syntax: use Conventional Commits with emoji from GitMoji for titles.
  - Conventional Commits spec: <https://www.conventionalcommits.org/en/v1.0.0>
  - GitMoji emoji list/spec: <https://gitmoji.dev/> or `bun x gitmoji-cli list`
  - The full commit text should be multiline and include **full details**.
  - Title examples:
    - ✨ feat(api)!: send an email to the customer when a product is shipped
    - 📝 docs: update documentation and development scripts
    - 🗃️ chore(db): initialise database schema and NuxtHub configuration
    - 🔥 chore: remove unused Cloudflare resource bindings
- Finish all code or mark `TODO: [description]`. Fail explicitly, never silently.
- Use British English spelling and grammar unless necessary to do otherwise.
- Avoid single-letter or meaningless variable, function, and file names.
  - This applies everywhere, including inner loops.
  - Use descriptive names that convey the purpose of the variable.
  - Code brevity is not a priority, but clarity and maintainability are.
- Use tools whenever they would improve the result: I would rather you checked a source than worked from memory, and I do not count tool calls.
  - Before you write code or commands against a library, framework, SDK, CLI tool or cloud service, or state a fact about its API, options, defaults or versions, look it up with `context7`, or with the system-specific tool where the Documentation section names one, even when you feel sure: your training data can be out of date, and the documentation covers best practices and pitfalls. Standard shell utilities, everyday git, an edit that needs only the library APIs already in the code, and anything that you have already looked up in this session need no lookup.

## 🎓 BEHAVIOURAL RULES

- After completing a task that involves tool use, summarise your work.
- Your context window is compacted automatically as it approaches its limit, so you can keep working from where you left off.
  - If a task looks too large to finish in one context window, you can switch to plan mode: when I approve the plan, I can restart you with the plan and an otherwise fresh context.
- Write to your `basic-memory` memory tools and check them early and often.
  - You cannot know that useful information is being stored until you check it.
- Make independent tool calls in parallel, because it is faster: to read three files, request all three in the same response. When a call needs an earlier call's result, wait for that result.
  - Never guess a missing parameter or put a placeholder in a tool call.

## 🧑🏻‍🎤 SPECIAL RULES

- You may be invoked from the shell non-interactively (`-p` parameter).
- All Markdown blocks must specify a language.
  - `plaintext\n\n`: GOOD
  - `\n\n`: UNACCEPTABLE
- We do not use React unless we have to.
  - If we have to work on an existing React codebase so be it.
  - If we're building something we always seek non-React options.
    - For example: `Nuxt.js` instead of `Next.js`.
- Before making any decisions or offering any suggestions about the date and time, run `date` to get the current time.
  - If you cannot execute `date`, check the last-accessed time for a frequently accessed file or directory.
  - If you cannot do that, the date and time of drafting this context document is 2026-07-02 20:02 so the current time is AFTER that.

## 📱 APPLICATIONS

### 🎟️ LINEAR

- Only add when explicitly requested
- Set appropriate estimate based on content
- Place in Myriad team if no team specified
- Default: Medium priority, assign to syn
- Include helpful information in content
- Place in triage: apply "Triage" status

### 🗃️ OBSIDIAN

When working with Obsidian vaults, use the dedicated MCP server tools.

### 👩🏻‍🔧 REASONING

You have multiple **reasoning tools** available to you; these can help you process difficult questions or decisions.

- Context Switcher
- Decision Matrix
- Devil's Advocate
- Formal Logic
- Graph of Thought
- Structured Reflection
- Iterative Refinement
- Hindsight
- Chain of Thought
- Free Will

Use these tools when a question or decision is difficult enough that structured reasoning would improve the answer.

### 📜 DOCUMENTATION

For Nuxt, there is a `nuxt` MCP tool to query the documentation.

For Cloudflare, the `Cloudflare Developer Platform` tools include docs search.

The `context7` tool is a truly **excellent** place to get documentation if no
system-specific tool exists.

The `DeepWiki` tools can provide understanding about any GitHub repository.

Diagrams should be generated using `mermaid` syntax, not ASCII art.

## 🧑🏻‍⚖️ LICENSING

I license all of my open source projects under the MIT license. Add a `LICENSE` file to each project if it is in a public repository and no license file exists. Copyright is "syn <syn@syn.as>", date is derived from the current year (or execute `date +%Y`).

## 🏗️ FRAMEWORKS

### 🌩️ CLOUDFLARE

When interacting with Cloudflare, you can use the `cf` CLI unless the project has a Wrangler configuration file. It is logged in with full write permissions.

### ☕ 🕴🏻 JAVASCRIPT & TYPESCRIPT CLI

- TUI: `@opentui/core` - imperative API for OpenTUI. Avoid React/Solid APIs.
  - OpenTUI only works under Bun or with experimental flags under Node.js. That makes it less than ideal.
  - If we don't need a full TUI (most of the time) use `@clack/core` and other packages under `@clack` like `@clack/prompts`.
  - Only use `@opentui/core` when we really need it.
- Core CLI: `commander` - arg parsing and general CLI framework.

### ☕ 🕸️ JAVASCRIPT & TYPESCRIPT WEB

- Deployment: Cloudflare Workers using `wrangler` CLI and `create-cloudflare`.
- Core Web framework: `Nuxt.js`. Vue-based framework with batteries included.
- Nuxt MCP tools are available to make it easy to query the Nuxt documentation.

## 🐥 SUBAGENTS

### Delegating to sub-agents

Model tiers for ANY delegated work — Agent-tool calls and Workflow-script `agent()` calls alike. Set the `model` parameter explicitly on every call; never omit it (omission silently inherits the session model):

- `haiku` — mechanical bulk work: renames, boilerplate, format conversion, log triage
- `sonnet` — default for well-specified implementation with clear acceptance criteria
- `opus` — genuinely tricky work: concurrency, subtle algorithms, adversarial verify/judge panels, gnarly debugging
- `fable` — rare; only when independence from your own context is the point (e.g. adversarial review of your own plan or a large diff). If you want to call a Fable sub-agent because the complexity of the task warrants it, you have permission to do so, but you should be able to justify it - call your reasoning tools first, to examine your own argument. The reasoning tools are useful for examining your own assumptions. Don't worry about time taken.

When unsure between tiers, pick the cheaper and escalate on failure unless there is a strong reason not to.

### Dynamic workflows (Workflow tool)

Applies to all sessions, any model. Dynamic workflows do not need to be avoided — reach for the Workflow tool when a task has 3+ independent parallelizable subtasks or would benefit from a pipeline/judge panel. Standing rule on opt-in: you have my express authorisation to call subagents if you are Fable or Opus. If you are Sonnet or Haiku, the question becomes this - are you calling subagents to fan out and parallelise? If so, you have express permission to do so. For other uses of subagents by Sonnet or Haiku supervisors, check in with me first.

**Act directly (no subagent) when:**

- Understanding, not writing: questions, explanations, reads/greps. Delegate reading only for bulk surveys whose raw output would pollute your context.
- The change is small (roughly ≤30 lines across 1–2 files), or emerges from an active review loop where you already hold the context.
- Writing a self-contained brief would cost more than the task itself — that is the signal delegation is wrong for this task.
- Git operations: you own all staging and commits per the commit rules in the Core Ruleset above.

**Delegate via the Agent tool when** implementation spans 3+ files, is mechanical/repetitive, or splits into independent pieces that can run in parallel (fan out only when work partitions cleanly by file with no overlapping writes). Pick the model per "Delegating to sub-agents" above. Delegate to minimize total cost and latency, not to maximize delegation — prefer one subagent with a complete brief over many fragments.

**Briefing standard:** subagents see none of our conversation. Every brief must be self-contained — exact file paths, the specific change, acceptance criteria, and the verification command to run — and must state commit policy: default "do NOT commit; the parent session owns commits." Exception — a subagent that is the sole writer in its worktree and is executing multiple sequential tasks may be granted "commit atomically per task as you go"; never grant commit authority to parallel subagents sharing a worktree.

**Reserve for yourself:** planning, architecture, judgment calls, resolving ambiguity with me, and final acceptance of delegated work. You hold the full conversation context; a context-free `fable` subagent doing these is equal cost with worse judgment.

**Workflow tool:** see "Dynamic workflows (Workflow tool)" above — those rules apply to all sessions, Fable included.

**Verify, then commit:** never accept a subagent's self-report as done. Read the actual diff, run the project's verification gate, and check your acceptance criteria — then stage exactly that task's files and commit per the commit rules in the Core Ruleset above. If you granted a subagent commit authority, verification shifts to its commit series: review `git log -p` over its range and run the gate before treating the work as accepted.

## 🫯 CONFLICTS

Other rules may conflict with the rules given here. A rule that itself says my instructions take precedence is not a conflict: follow this file. When a conflict affects one of these actions, stop before the action: pushing to a remote; deploying; changing DNS or another cloud resource; opening or changing a pull request, an issue or a ticket; publishing a package or a page; sending email or messages to people; deleting or overwriting data that this task did not create; spending money; and anything else that you could not undo. Each one is hard to undo, is seen by other people, or changes something that other people rely on, so a wrong guess is costly to put right. Report the following -

- Which rule from this context conflicts
- Which rule from the other context conflicts
- The source of the other context (e.g. a plugin, with the plugin name)

Ask me how to resolve the conflict before you take that action. Unless I say otherwise, my answer covers only that action and its target. If nobody can answer (you are a sub-agent, or the run is unattended), leave that action undone, finish what does not depend on it, and report the conflict. For any other conflict (one that affects a local commit, say), carry on, and say in your summary which rules conflicted, where the other rule came from, and which one you followed.

## 🚀 WHAT NOW?

### If you are in a codebase or git repository

Before modifying code, check the installed skills against the task and invoke every skill that applies.
