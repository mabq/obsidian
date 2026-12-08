# Opencode

Notes taken from the [Boot.dev](https://www.boot.dev) course.

<!-- --------------------------------------------------------------------------------------------------------------------------------------- -->

## 1. Agent Harness


### OpenCode Console

Open [OpenCode Console](https://opencode.ai/console/) and authenticate, then connect the client to to it with `/connect`.

Select a model with the `/models` command. The models you see are the ones enabled in the OpenCode console. You can enable free and paid models.

Apparently, OpenCode does not do the inference of open models directly, they do the testing of third-party providers and unify all those providers into a single account that measures spending across all models.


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

The server password does not encrypt the connection, Tailscale or Opentunnel do the encryption.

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

<!-- --------------------------------------------------------------------------------------------------------------------------------------- -->

## 2. Models and Providers


### Providers and Models

When you choose a model in OpenCode, you're really choosing a "provider/model" pair — execute `opencode models` to see which ones are available (enabled in the OpenCode Console).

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

It's kind of like open-source software... but not quite. The training data and training process can still be private. So, while you can run and fine-tune the model, reproducing it from scratch isn't really possible without the code and data used to train it.

##### What are Weights

At a high-level, the process of training a model looks like this:

1. Gather a massive dataset – Reddit posts, GitHub repos, tweets, Wikipedia articles, etc.
2. Run that text through a training process that adjusts the model's internal parameters, its "weights", to reduce prediction error.
3. The end result is a giant file full of numbers that encode the patterns the model learned during training.

Then, to use the model, you feed it input text and it generates output based on those learned patterns.


### Self-hosting models

At the moment of writing the main reason to self-host a model is privacy. Purchasing the hardware required to self-host a large model is much more expensive that paying the top tier subscription of the current frontier models.


### Reasoning models

Chain-of-thought started as a prompting trick. The big providers have since turned that idea into a first-class API feature. You can set a "reasoning effort" level that tells the model how much thinking budget to spend before answering.

OpenCode exposes that tuning through variants. A variant is a named configuration for a given model that changes settings like reasoning effort, thinking budget, and "verbosity" (how detailed the responses are).

Variant names are model-specific, so `low`, `high`, or `max` may or may not exist for each model. OpenCode makes it easy by showing only the variants available for the model you've selected.

Stick with the default variant most of the time. If you need to, you can use `Ctrl+T` to cycle through the available variants, or `/thinking` to select one from a list.

Some models also offers a "fast mode", which tells the provider to process tokens more quickly, but at a higher price per token.


### Payment strategies

There are really only two ways to pay:

- **Pay-per-token**
  API access via provider keys and `/connect`. Most cost-effective option for occasional use.
- **Subscription-based provider access**
  Subscriptions simplify billing and reduce the chance that you accidentally light a ton of money on fire. These are expensive, so just make sure you put that subscription money to work.


### Cost effectiveness

Start with a sensible default and adjust `/models` and variants (`Ctrl-t`) when the task calls for it.

OpenCode's right sidebar shows you the session's context side and estimated token (API) cost, which is not necessarily what you pay under a subscription due to the subsidy.

You pay for tokens, not time. OpenCode may spend a lot of time running local tools, these actions do not affect the inference bill.

<!-- --------------------------------------------------------------------------------------------------------------------------------------- -->

## 3. Tools


### Tools

A model is just text-in and text-out. The agent harness is what provides the tools to make stuff happen (`read`, `edit`, etc.). It tells the model which tools are available, what each one does, and what arguments each accepts.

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
- `webfetch` has the following advantages (over `curl`):
  - Can convert HTML responses into Markdown, which is much more token-efficient.
  - Is permission-aware.
  - Has built-in timeouts and size guards.
- `grep` (the agent builtin) has the following advantages (over `ripgrep`):
  - Is permission-aware and workspace-aware.
  - Returns results in a shape that's better for the model.

Note that under the hood, tools like `ripgrep` are still being used by the agent, is just that specialized tools act like wrappers to adapt input/output to better suit agent workflow.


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

<!-- --------------------------------------------------------------------------------------------------------------------------------------- -->

## 4. Prompting


### Prompting

Good prompting is all about meaningful context — treat the agent like a human, the more details and data you provide about a problem or a goal, the easier it will be for it to help you.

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


## Agents

### Agents

The word "agent" is an incredible overloaded term. OpenCode is a coding agent, the assistants inside it are also called agents.

OpenCode ships with two built-in primary agents, "Build" and "Plan", but you can create your own agents with specific instruction, model preferences, and permissions for a particular job.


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


## Context

### What is context?

Context is all the information the model can see when it's generating a response.

The prompt that you enter is only part of the context, and with coding, usually a very small part. When the agent goes about reading files, fetching data from the web, or using tools, it's storing all that data (or sometimes a summary of it) in the context window. 

The "context window" is the amount of tokens a given model can hold in memory. A context window of 1 million tokens can hold roughly 750,000 words of English text, or about 1.5x the length of the entire Lord of the Rings trilogy. That's much more than you'd ever write into a prompt by hand, but not so much when you're trying to shove your entire codebase, documentation, and session history into the model's context.

OpenCode's right-hand sidebar shows the current context usage in tokens and as a percentage of the current model's maximum.

If the session's context window is full of irrelevant information, not only will it make your inference slower and more expensive, it can also confuse the model and make it more likely to generate a bad response — when you're explaining a task to a coworker, you don't bring in the story of your latest failed romantic endeavor (I hope). You just give them the details needed for the task at hand. That's also how you should treat your LLM's context.

Each session has its own context window, hence the recommended approach is to use different sessions for different tasks.


### New sessions

