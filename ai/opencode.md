# Opencode

Notes taken from the [Boot.dev](https://www.boot.dev) course.

## Ch1. Agent Harness

### OpenCode Console

The OpenCode [console](https://opencode.ai/console/) is where you manage you OpenCode subscription.

Authenticate through its website and connect with `/connect`.

Select a model with `/models` — the models you see are the ones enabled in the OpenCode console. You can enable free and paid models.

OpenCode does not necessarily do the inference of open-weight models themselves. They work as an abstraction layer, so that you don't need to manage many providers, with your OpenCode account you get a single account that measures spending across all models. You pay OpenCode and they pay the actual providers — volume discount allow OpenCode to get better prices from big providers.

### The Unix Philosophy

Agent-friendly projects have:

- Robust test suites
- Strictly enforced styles, formatting, and (ideally) static typing
- Well-organized file structures
- Clear and consistent naming conventions
- Well-written code and a sane architecture

Slop goes in, slop comes out!

### OpenCode config

Configures the OpenCode agent, things like:
- Providers and models
- Permissions — what actions not allowed
- Agents
- MCP servers
- Context management

Per-project config files have precedence over the global config file. See [here](https://opencode.ai/docs/config).

Secrets can be included with substitutions.

###  CLI config

CLI- and TUI-specific preferences are stored in `cli.json`, things like:
- Theme choices
- Keybindings
- Diff display
- Scroll behavior

### Remove server

Run OpenCode server on any machine, access it from any other machine/phone over the internet.

Use Tailscale, instead of the default [Opentunnel](https://opentunnel.xyz/), to only expose the server to your tailnet, not the entire internet.

The server password does not encrypt the connection, Tailscale or Opentunnel do.

Use the following commands to set it up:

```sh
# Set a fixed server password (recommended for non-interactive clients)
opencode service set password 'a-long-secret'
# Check
opencode service get password

# Start Opencode server
opencode service start
# Check
opencode service status

# Expose the server through "Tailscale serve"
# `https://<machine-name>.tail3088b1.ts.net` → `http://127.0.0.1:49374`
tailscale serve --bg 49374

# Generate pairing links pointed at the Tailscale URL
opencode pair --url https://<machine-name>.tail3088b1.ts.net

# Connect from another device on the same Tailnet
# - Open the pairing link in a browser, or
# - In the mobile app, scan the code or enter `https://nuc-1.tail3088b1.ts.net` as the server address, or
# - From another CLI: `OPENCODE_PASSWORD='a-long-secret' opencode --server https://nuc-1.tail3088b1.ts.net`
```


## Ch2. Models and Providers

When you choose a model in OpenCode, you're really choosing a "provider/model" pair — execute `opencode models` to see which ones are available (the list shows the ones enabled in the console).

- The **model** (LLM) determines the raw capability — e.g. `gpt-5`, `claude-sonnet-4-5`, `gemini-3.1-pro`, or `deepseek-v4.1-flash-free`. Different models have different strengths and weaknesses.
- The **provider** determines the experience around that capability — e.g. authentication, pricing, rate limits, latency, uptime, and privacy promises.

Notice that the same model can be available through several different providers. The company that trained it isn't necessarily the provider you access it through (inference). For example, `anthropic/claude-sonnet-4-5` and `opencode/claude-sonnet-4-5` are both valid provider/model pairs.

### Model costs

Input tokens are generally much less expensive than output tokens, and are cached aggressively, further reducing costs. That said, the volume of input tokens when coding tends to be massive, so they can still dominate the overall bill compared to output tokens.

When people talk about "AI costs", they usually mean one of two things:

- **Training costs** — the cost of turning the training data into model weights. This is a massive upfront expense for labs like Anthropic and xAI, sometimes hundreds of millions of dollars for a frontier model.
- **Inference costs** — the cost of using the trained model to generate predictions. This is what you're paying for when you use OpenCode Go or any other provider to code with AI.

Check OpenCode prices per model in the console.

### Open-Weight models

Kind of like open-source software, but not quite. The training data and training process can still be private. So, while you can run and fine-tune the model, reproducing it from scratch isn't really possible without the code and data used to train it.

At a high-level, the process of training a model looks like this:

1. Gather a massive dataset – Reddit posts, GitHub repos, tweets, Wikipedia articles, etc.
2. Run that text through a training process that adjusts the model's internal parameters, its "weights", to reduce prediction error.
3. The end result is a giant file full of numbers that encode the patterns the model learned during training.

Then, to use the model, you feed it input text and it generates output based on those learned patterns.

### Self-hosting models

At the moment of writing the main reason to self-host a model is privacy. Purchasing the hardware required to self-host a large model is much more expensive that paying a top tier subscription of the current frontier models.

### Reasoning models

Chain-of-thought started as a prompting trick. The big providers have since turned that idea into a first-class API feature. You can set a "reasoning effort" level that tells the model how much thinking budget to spend before answering.

OpenCode exposes that tuning through variants. A variant is a named configuration for a given model that changes settings like reasoning effort, thinking budget, and "verbosity" (how detailed the responses are).

Variant names are model-specific, so `low`, `high`, or `max` may or may not exist for each model. OpenCode makes it easy by showing only the variants available for the model you've selected.

Stick with the default variant most of the time. If you need to, you can use `Ctrl+T` to cycle through the available variants, or `/thinking` to select one from a list.

Some models also offers a "fast mode", which tells the provider to process tokens more quickly, but at a higher price per token.

### Payment strategies

There are really only two ways to pay:

- Pay-per-token —  API access via provider keys and `/connect`. Most cost-effective option for occasional use.
- Subscription-based provider access — subscriptions simplify billing and reduce the chance that you accidentally light a ton of money on fire. These are expensive, so just make sure you put that subscription money to work.

### Cost effectiveness

Start with a sensible default and adjust `/models` and variants (`Ctrl-t`) when the task calls for it.

OpenCode's right sidebar shows you the session's context side and estimated token (API) cost, which is not necessarily what you pay under a subscription due to the subsidy.

You pay for tokens, not time. OpenCode may spend a lot of time running local tools, these actions do not affect the inference bill.


## Ch3. Tools

### Tools

A model is a mathematical function that only accepts text as input and only produces text as output. The agent harness is what actually make stuff happen via tool calls (`read`, `edit`, `fetch`, etc.). It tells the model which tools are available, what each one does, and what arguments each accepts.

The model generates a tool call (a structured request naming the tool and supplying its arguments), the agent parses that request, calls the tool, and adds the contents of the file that it read back into the model's context. The model can then use that information to respond to you or choose another tool call.

> [!note]
> The term "agent" (alone) refers to both, the combination of the model and agent harness.

### Builtin tools

Good agent harnesses include all the tools required to code. No need to install them yourself.

### Specialized tools

Agent builtin tools are specifically designed for agent workflow, specialized tools are nice because:
- They give the model a cleaner interface.
- You can control their availability and versioning in the agent.
- They return more structured output.
- They let you control permissions more tightly.

For example:
- `webfetch` has the following advantages (over tools like `curl`):
  - Converts HTML responses into Markdown (a much more token-efficient format).
  - Is permission-aware.
  - Has built-in timeouts and size guards.
- `grep` (the agent builtin) has the following advantages (over tools like `ripgrep`):
  - Is permission-aware and workspace-aware.
  - Returns results in a shape that's better for the model.

Under the hood, tools like `ripgrep` are still being used by the agent, is just that specialized tools act like wrappers to adapt input/output to better suit agent workflow.

### Custom tools

Every OpenCode custom tool comes from a plugin.

Custom tools extend the ability of the agent to perform actions that are project specific, like reading from a private database. Providing a plugin for these avoid forcing the agent to reinvent the same script every time it needs that action. 

Defining a new tool for a project/repo just means adding a small plugin file under `.opencode/plugins/`.

### Create a custom tool

Tools (and the plugins that define them) can be project-specific (`.opencode/plugins/`) or apply to all your personal projects (`~/.config/opencode/plugins/`).

Opencode prefers Typescript for plugins. See how to create a plugin [here](https://www.boot.dev/lessons/8d8e80aa-2598-40ff-9659-3e2553025c14).

### Tool permissions

Rules can be defined in opencode's config file, each rule can be set to `allow`, `ask` or `deny`.

> [!note]
> OpenCode starts fairly permissive, most permissions default to `allow`, including `external_directory` for accessing directories outside where OpenCode was started.

Each rule matches an `action` and a `resource`. A resource can be a path, command, URL, search query, skill ID, or subagent ID. Both fields support wildcards.

Rules are evaluated in order, and the last matching rule wins, so put broad defaults first and narrow exceptions later.

### Sandboxing

Useful when you're running unfamiliar code or dependency install scripts, working near sensitive data, or letting an agent run more autonomously with fewer approval prompts.

Use a separate machine, a dedicated virtual machine locally or in the cloud, or a Docker container/Docker sandbox. Keep in mind that a container can still change a host folder that you mount with write access, credentials and network access can also let code inside the sandbox affect systems outside it.

## Ch4. Prompting

### Prompting

Good prompting is all about meaningful context — treat the agent like a human, the more meaningful details and data you provide about a problem or a goal, the easier it will be for it to help you.

- Be specific (you need strong technical skills to be able to do this)
- Define constraints
- Describe edge cases
- Provide validation instructions

### Plan agent

In Opencode you can toggle between build mode and plan mode with `Shift+Tab`.

- If you're confident about what you want, stay in build mode but force the agent to write a plan, then review it and clarify any points before it implements.
- If you're not confident about what you want, force the agent to ask you clarifying questions before it proposes a plan. Making the agent ask you questions is one of the best "productivity hacks", particularly when you're feeling blocked on a task. Agents are much better at helping you brainstorm and clarify your ideas, than they are at producing creative ideas on their own.

### Canceling

Press `Esc` twice to cancel the current work — canceling preserves the conversation context and doesn't undo changes already made.

### Steering

Press `Enter` to send a steering message that changes the work in flight. This is the default behavior.

### Queueing

Press `Ctrl-x` + `Enter` to queue a new message, the agent waits until the current work is done, then sends the queued message.

### The prompt box

Use `@` to select a text file, that saves the model from having to request a read-file tool call (large files can be truncated).

Start the prompt with `!` to run a simple shell command — no interactive commands.

### Prompt examples

- [OpenAI's Prompt Guidance](https://developers.openai.com/api/docs/guides/prompt-engineering)
- [Anthropic's Prompt Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Google's Prompt Design Strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)

Some tips:

- Clarify scope — specify which section of the project you want to act on.
- Provide implementation constrains — specify how you want it to act (e.g. creating new features, editing existing functionality, etc.).
- Point the AI to existing patterns — tell it where to look for similar patterns.
- Break massive tasks into smaller steps.

### Speech to text

Talking is easier and faster than typing. Use speech-to-text tools to be able to provide more detailed prompts.


## Ch5. Agents

The word "agent" is an incredible overloaded term. OpenCode is a coding agent, the assistants inside it are also called agents.

OpenCode ships with two built-in primary agents, "Build" and "Plan", but you can create your own agents with specific instructions, model preferences, and permissions for a particular job.

### Temperature

Nearly all LLM providers support settings that control the model's behavior outside the prompt itself. One of the most common is "temperature".

- Lower temperature (closer to `0.0`) means more focused responses, less randomness.
- Higher temperature (closer to `1.0`) means more variety and "creativity" (scare quotes intended),  less control over the output.

Use the defaults unless you have a clear problem that's best addressed by changing temperature.

### Custom agents

Agents can be specified in either [Markdown or JSON](https://opencode.ai/v2/docs/agents#formats).

Markdown files go into:
- `.opencode/agents/` for a project-specific agent
- `~/.config/opencode/agents/` for a global agent 

Switch between available agents with `Ctrl + Tab` — new agents should appear automatically, if they don't try `/reload`.

Review the lesson to see how to create a reviewing-only agent.

### Max steps

Limit the agent's ability to spin its wheels with the `steps` setting. Each step is one model response, which can include multiple tool calls. The results of those calls feed into the next step. On the final step, OpenCode disables tool calls and asks the model to summarize.

Can be very useful when you're building an automated pipeline that uses an agent, with something like `opencode run`.

### Subagents

Subagents are specialized agents that your primary agent can spin off concurrently to tackle narrower jobs.

OpenCode ships with two built-in subagents:
- `general`: a general-purpose worker that can research and execute multi-step tasks
- `explore`: a fast, read-only worker for codebase and web exploration

The big advantage is isolation. When a primary agent invokes a subagent, that work happens in a child session instead of cluttering the context of the parent session with every search, command, and intermediate thought.

Subagents can also be cost-efficient because the isolated session can use a different model. They can also be faster because subagents can run in parallel. 

Subagents are mostly called autonomously by your primary agent, just like any other tool. However, you can also invoke them manually with the `@` symbol, for example `@explore go find all the files related to authentication and summarize their contents for me`.

### Task permissions

Just because a subagent exists doesn't mean every agent should be allowed to invoke it. You can control that with [subagent permission rules](https://opencode.ai/v2/docs/agents#permissions).

These rules only restrict what an agent can invoke automatically. They do not stop you from manually invoking a subagent directly through the UI.


## Ch6. Context

### What is context?

Context is all the information the model can see when it's generating a response.

> The prompt that you enter is only part of the context, and with coding, usually a very small part.

When the agent goes about reading files, fetching data from the web, or using tools, it's storing all that data (or sometimes a summary of it) in the context window. 

The "context window" is the maximum amount of tokens that a given model can process in a single call. A context window of 1 million tokens can hold roughly 750,000 words of English text, or about 1.5x the length of the entire Lord of the Rings trilogy. That's much more than you'd ever write into a prompt by hand, but not so much when you're trying to shove your entire codebase, documentation, and session history into the model's context.

OpenCode's right-hand sidebar shows the current context usage in tokens and as a percentage of the current model's maximum.

### New sessions

> If the session's context window is full of irrelevant information, not only will it make your inference slower and more expensive, it can also confuse the model and make it more likely to generate a bad response.

When your current session's context is getting too large, or more importantly, you're noticing that the model is referring back to old irrelevant instructions, assumptions, or data – just start a new session with `/new`.

Use the `/sessions` command to jump back and resume any previous session at any time. Or use the tabs along the top of the TUI.

### Token economics

Generally speaking, more tokens mean more cost. And larger context = more input tokens.

Accumulation — each time you send a message, the LLM has to reprocess the entire conversation. It doesn't only process the new message like a human would. If your session already has 100,000 tokens in context, sending 10 more messages in that conversation means at least 1 million input tokens, even if no other tool calls are made.

> Models are stateless, they do not have memory between calls, they process the entire context given to them on each call.

Caching — the inference server keeps previously computed Key and Value numbers in GPU memory keyed by the sequence of tokens that produced them. When your next request arrives with the same starting tokens, the inference server looks up the matching prefix, injects the stored Key/Value tensors directly into the attention layers, and only runs Prefill on the new tokens at the end.

### Ignoring files

Make sure you have a proper `.gitignore` file in place. OpenCode's `read` tool uses `ripgrep` under the hood, which respects `.gitignore` files, so it won't bloat context with directories like `/node_modules`. 

To add or remove additional directories without messing with what you want to track with git, create a `.ignore` file in the root of the project — use `!<dir>/` to re-include a directory in search results, and `<dir>/` to excludes additional directories not mentioned in `.gitignore`.

### Lost in the middle

For long prompts (and especially reusable prompt templates), make sure the goal and the key constraints are as easy to find as possible. State them up front, and consider a short reminder at the end when there's a lot of supporting material in the middle.

### Compactation

OpenCode automatically compacts the session context as it approaches the context window limit, so you'll likely never hit a "hard stop". You can also trigger it manually with `/compact`.

Compactation is a lossy process — the context window is summarized, the summary is retained and older messages are dropped. Actually, earlier messages remain saved on disk, but the model continues the session using the shorter context. 

You can configure [compactation settings](https://opencode.ai/v2/docs/compaction#settings) in `opencode.jsonc`.

### Undo and redo

OpenCode's snapshot capture requires a Git repository and is on a best-effort basis — `/undo` can't reverse all side effects of shell commands, e.g., changes to databases or files outside the working repo, effects on running processes, and network operations. So, it's a convenience, but not a replacement for good Git hygiene and backups.

After running `/undo` and before submitting another prompt, you can use `/redo` to restore the conversation and files to the state that you just rolled back from. Submitting a new prompt makes the undo permanent, so you can no longer redo it.

A quick `/undo` + re-prompt is a lot faster than trying to explain to the AI what went wrong and how to get back on track.

### Forking

Another powerful context-manipulation command is `/fork`. It creates a new session with the same context as the current session – while also letting you quickly choose a "fork point" from the recent message history.

The fork separates the conversation, but both sessions share the same working directory. Returning to the original session does not undo file changes made in the fork — you can always `/fork` and instruct the model to copy the files into a new worktree.

### Secrets in context

Developer secrets (passwords, API keys, tokens, etc.) can leak into "context" in many ways, not just through committed code.

Giving a remote model access to your plain-text secrets is a BIG risk and should absolutely be avoided.

OpenCode's default permissions allow read for most files, but `.env` files ask for your approval by default — you can still leak secrets by:

  - Pasting API keys directly into the chat
  - Approving a shell command that prints secret values
  - Letting logs dump authentication tokens into the terminal
  - Allowing OpenCode to run a script that accesses other parts of the filesystem
  - Copying or exporting a contaminated session into another system

Tune your permissions to deny reads of files you use for secrets, for example add this rule to `opencode.jsonc`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "read", "resource": "*.secrets", "effect": "deny" },
  ],
}
```


## Ch7. Rules (AGENTS.md)

All coding agents add the content of `AGENTS.md` files automatically to the context of every new session — keep the content of these files short, remember that every token is a recurring cost, and it competes with your actual prompt for attention.

### Scope

Rules on different files are combined, not replaced. For example, say you have the following files:

  - Project-level
    - `AGENTS.md` — project root-level rules which are loaded for every new session.
    - `packages/api/AGENTS.md` — API-specific rules. These are only loaded once the agent successfully reads a file or lists a directory inside `packages/api/`.
    - `packages/web/AGENTS.md` — web-specific rules, only loaded when using files inside that directory.
  
  - Global
    - `~/.config/opencode/AGENTS.md` — personal rules applicable to all projects. Things like "Always leave changes unstaged for my review"  or  "You can find examples of my writing style in `~/prose`".

Having multiple scoped files avoid loading context that is not required for the current task — it will not only increase costs, but also confuse the agent with unnecessary information.

### File content

The following sections are normally included:

- Style guide — code patterns that you do and do not like, include examples.
- Testing guide — how and when to write tests, how to run them, and how to set up dependencies if there are any.
- Database schema — show the agent where to find the files that help it understand the schema.
- Project structure — a very high-level overview of the repo so the agent knows where to look for things. Be careful about being too detailed here. The agent is really good at traversing file trees, and an out-of-date summary is worse than none at all. 
- Git workflow — explain how you want your agent to interact with Git (if at all) when making a change. Maybe this should be in a global `AGENTS.md` since it is a personal preference.
- Tools / Scripts — what tools to use for specific tasks.

What should not be included:

  - Don't duplicate what's already in your `README.md` or other documentation. Just tell your agent where to find those files if they're needed.
  - Don't be redundant; state each rule once with just one or two examples.
  - Don't put secrets or credentials in here. This file should be committed.
  - Don't try to teach the model how to write code, it already knows that.

For existing projects, you can use the `/init` command to automatically create an`AGENTS.md` file in the project root and then edit it manually to your liking.

The more specific you can be, the better the agent will comply. Review OpenCode's own [agent.md](https://github.com/anomalyco/opencode/blob/6baad7fc3e15e1ff5859f43de62892052d4e6c32/AGENTS.md) for inspiration.

### AGENTS.md vs. README.md

`README.md` is documentation for humans. An agent can read it, but you should only instruct it to read it on an as-needed basis. A `README.md` can be long, include narrative, have badges, screenshots, installation steps, a changelog link and anything else humans need to know at a glance about the project.

`AGENTS.md` is for machines, it is loaded into the system prompt at the start of every single session, so keep it short. 

### Update often

An out-of-date `AGENTS.md` is worse than no `AGENTS.md` at all.

Update it whenever you:

  - Rename or restructure important directories
  - Change your test/lint/build commands
  - Add or remove major dependencies
  - Establish a new convention (or retire an old one)
  - Notice the agent repeatedly doing something wrong

## Ch8. Feedback loops

Feedback loops are simple, yet they are what make agents so useful:

  1. Make a change
  2. Run some kind of check — unit tests, integration tests, formatters, linters, type checkers, compilers, etc.
  3. Inspect the results of that check — agents work best when the check result is easily structured in text, e.g. pass/fail + reason.
  4. Repeat — iterate on the feedback of the last action

Great feedback loops do two things:

  1. Catch bad changes quickly (before the agent builds on top of them)
  2. Give the agent precise feedback about what failed so it can make a fix without guessing

### Static Typing

Statically typed languages allow the model to detect any issue the instant it happens, rather than letting bad assumptions compound across a dozen files. Static analysis can immediately tell the model that it:

  - Called a function with the wrong arguments
  - Returned a value of the wrong type from a function
  - Accessed a field that doesn't exist
  - Broke an interface contract somewhere downstream

### Automatic formatting

Always use a code formatter — it reduces token spending and meaningless diffs.

- [oxfmt](https://oxc.rs/docs/guide/usage/formatter.html) for JavaScript/TypeScript, HTML, CSS, Markdown, and more
- [ruff](https://docs.astral.sh/ruff/) for Python
- [gofmt](https://pkg.go.dev/cmd/gofmt) for Go

Make formatting and linting deterministic at the project level, so it doesn't depend on who or what edited the file:

  - A shared config file in the repo (`biome.json`, `rustfmt.toml`)
  - A pre-commit hook or CI check (`biome check`, `cargo fmt --check`, `cargo clippy`)
  - Tell your agent (via `AGENTS.md`) to make formatting changes only as a last step, after all the logic changes are done. This will make things faster.

With that in place, the code comes out consistent whether you, an agent, or a teammate wrote it, and the editor setup is just a convenience on top.

### Tests

Linters and type checks tell the agent whether the code is structurally valid. Tests tell it whether the code does the right thing. There are two types of tests, generally speaking:

  - [Unit tests](https://dave.cheney.net/2019/05/07/prefer-table-driven-tests) for fast, local correctness checks
  - [Integration tests](https://en.wikipedia.org/wiki/Integration_testing) for realistic end-to-end behavior

If your agent keeps "fixing" one bug while creating another, that's a strong signal that your test coverage is too thin or your test loop is too slow. When the agent can run `go test ./...` or `pytest` after every change and get an immediate PASS/FAIL, it self-corrects much more reliably.

### AI and Test economics

AI can help you increase test coverage at no extra cost, just keep in mind that redundant, brittle, or meaningless tests do not add any value. Good tests communicate expected behavior.

Also note that keeping tests for sections of the code that change often may slow you down without providing any value at all.


## Ch9. Skills

The purpose of skill files is to save you from typing the same prompt over and over again. Skills are only loaded when required — invoked automatically by the agent or manually by the user.

A [skill](https://opencode.ai/v2/docs/skills) is just a directory with a markdown file that has a YAML frontmatter at the top. Skills are stored in:

  - Project-specific skills: `.agents/skills/<name>/SKILL.md`
  - Global (personal) skills: `~/.agents/skills/<name>/SKILL.md`

    **Note:** The directory `<name>` determines the skill's ID; its frontmatter name is just a display label. Keep them the same to avoid confusion.

For example, a skill called `talk-to-database` could tell the agent how to connect to the production database safely (and in read-only mode) so that it can answer questions about the data without having to re-explain all the steps specific to that given setup each time. See a example skill [here](https://www.boot.dev/lessons/25abb859-dfa4-4346-b0b6-60551ab35de6). 

### Using skills

OpenCode exposes skills through the native `skill` tool —  meaning that your agent can see which skills are available and choose one automatically when it fits the task.

You can also invoke a skill manually — e.g. `@pull-request` for a skill at `.agents/skills/pull-request/SKILL.md`.

You can also use `/skills` to open a searchable list of skills if you can't remember the exact name.

### Skill permissions

Just like tools, skill permissions can be controlled via `opencode.jsonc` — same modes (`allow`, `ask` and `deny`) and wildcard rules.

### Composable skills

Simpler / single-purposed skills can be called directly or composed to form more complex sequences. Each skill file should focus on one thing and do that thing well.

### Skill, Tool, or Agent?

  1. A tool is mostly custom code with defined inputs and outputs.
  2. A skill is mostly a custom prompt with some optional assets on disk.
  3. An agent is mostly a "mode of operation" that uses tools and skills with a specific set of permissions and settings.

### Custom commands

Custom commands are like prompt templates that only you (the user) can call.

Stored in `.opencode/commands/<name>.md` — invoked with `/<name> [arguments]`.

It works like a template because inside the file you can use:

  - Positional arguments like `$1`, `$2`, and `$ARGUMENTS` — these are replaced by whatever you type after the command when calling it.
  - Shell output injection — these are replaced by whatever the command returns.
	```
	!`<command>`
	```

NOTE: File references, like `@path/to/file`, do not work in a command prompt.

## Ch10. MCP

[MCP](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) (Model Context Protocol) is an open-source standard for connecting AI applications to external systems.

Using MCP, AI applications like OpenCode or Claude can connect to data sources (e.g. local files, databases), tools (e.g. search engines, calculators) and workflows (e.g. specialized prompts), enabling them to access key information and perform tasks.

Think of MCP like a USB-C port for AI applications. Just as USB-C provides a standardized way to connect electronic devices, MCP provides a standardized way to connect AI applications to external systems.
 
#### MCP architecture

There are three main components to an MCP system:

  - MCP Host — the AI application coordinating everything. OpenCode is this.
  - MCP Client — a component the host creates to maintain one connection to one server. OpenCode creates a dedicated client for each MCP server you add.
  - MCP Server — the program that actually provides the tools, such as Stripe's hosted server.

So when a tool is called, the host uses the relevant client, which sends a JSON-RPC message (remote procedure call format encoded in JSON) over [stdio](https://en.wikipedia.org/wiki/Standard_streams) (local) or [streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) (remote) to the server. The server runs the tool and returns the result.

#### MCPs vs. APIs

A traditional API is designed to be used by a programmer, it has its own documentation, endpoints, and authentication format, and someone must write specific code to connect to it. An MCP server on the other hand is designed to be used by an AI model.

The main differences are:

  - Automatic discovery — the agent asks the MCP server, "What can you do?" and receives a list of tools with natural-language descriptions. With a traditional API, someone would have to read the documentation and program each call.
  - Standard format — all MCP servers use the same protocol, so a client that knows how to connect to one can connect to any of them.
  - MCPs are designed for model decision-making — tool descriptions are written in a way that helps the model understand when to use them.

> An MCP server typically does not replace the API; rather, it wraps it. Internally, the MCP server continues to call the API. MCP serves as the layer that makes it "understandable" for agents.

### Configure MCP

[Configure MCP servers](https://opencode.ai/docs/mcp-servers/) in your OpenCode config:

  - Project-level — `opencode.jsonc` (in the project root)
  - Global: `~/.config/opencode/opencode.jsonc`
  
> MCP tools consume model context, so add only the servers you need.

### OAuth

Most remote MCP servers require authentication of some sort. OpenCode supports two forms of authentication:

  - [API-key-style](https://en.wikipedia.org/wiki/API_key) auth through custom headers.
  - [OAuth flows](https://oauth.net/2/) that OpenCode can kick off and manage.

When the server reports that it needs authentication, start the sign-in flow with `/mcps` or with `opencode mcp auth <name>`. Open the authorization URL it gives you in a browser.

**OpenCode** stores the resulting credentials outside your project configuration. You shouldn't need to manage that storage directly. Use `opencode mcp logout <name>` when you want to remove credentials.

If the MCP server doesn't support [Dynamic Client Registration](https://oauth.net/2/dynamic-client-registration/) (e.g. GitHub), you need to manually register and provide a client ID and secret in the config — keep secrets out of the config file with `{env:SOME_VAR}`. For more information see the provided example.

#### CLI commands

If you're having trouble with authentication, here are a few of the commands that can help you debug:

  - `opencode mcp list` — list all servers and their authorization status
  - `opencode mcp auth <name>` — authenticate with an MCP server.
  - `opencode mcp logout <name>` — remove stored credentials.

### Codemode

Code mode is a technique in which an AI agent, instead of exposing each MCP tool to the model as a separate tool call, presents the tools as a code API (typically in TypeScript or JavaScript) and lets the model write a script that uses it. The agent runs that script in a sandbox, where it can call several tools, chain their results, loop over data and filter it, returning only the relevant output to the model. Its main role is to reduce the number of round trips between the agent and the model and to keep unnecessary tool definitions and intermediate data out of the context, which saves tokens. The model still doesn't execute anything itself, and it can follow up with more scripts if the result shows that further work is needed.

For more information about Codemode and how agents interact with LLMs, read [Code Mode: The better way to use MCP](https://blog.cloudflare.com/code-mode/) Cloudflare's article.

> A good rule of thumb is to use direct tool calls for a few simple actions or when the model needs to judge each result, and code mode for many tools, long chains, loops or large amounts of data.

> Model makers that also build agents, such as Anthropic with Claude Code or OpenAI with Codex, can train their models on the kinds of tools and workflows those agents use. A model may therefore perform better in one agent than in another, and some agents adjust their prompts or editing tools depending on the model.





















