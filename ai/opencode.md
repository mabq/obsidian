# Opencode

Notes taken from the [Boot.dev](https://www.boot.dev) course.

## Agent Harness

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


## Models and Providers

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
 <br> 
- **Subscription-based provider access**
  Subscriptions simplify billing and reduce the chance that you accidentally light a ton of money on fire. These are expensive, so just make sure you put that subscription money to work.


### Cost effectiveness

Start with a sensible default and adjust `/models` and variants (`Ctrl-t`) when the task calls for it.

OpenCode's right sidebar shows you the session's context side and estimated token (API) cost, which is not necessarily what you pay under a subscription due to the subsidy.

You pay for tokens, not time. OpenCode may spend a lot of time running local tools, these actions do not affect the inference bill.


## Tools

### Tools

A model is just text-in and text-out. No actions at all.

The agent harness provides the tools that make stuff happen (`read`, `edit`, etc.). It tells the model which tools are available, what each one does, and what arguments each accepts.

The model generates a tool call (a structured request naming the tool and supplying its arguments), the agent parses that request, calls the tool, and adds the contents of the file that it read back into the model's context. The model can then use that information to respond to you or choose another tool call.

> [!note]
> The term "agent" (alone) refers to both, the combination of the model and agent harness.


### Builtin tools

Good agent harnesses already come with all tools required to code builtin. No need to install them yourself.


### Specialized tools

Agent builtin tools are specifically designed for agent workflow, specialized tools are nice because:

- They give the model a cleaner interface.
- You can control their availability and versioning in the agent.
- They return more structured output.
- They let you control permissions more tightly.

For example:

- `webfetch` has the following advantages over `curl`:
  - Can convert HTML responses into Markdown, which is MUCH more token-efficient.
  - Is permission-aware.
  - Has built-in timeouts and size guards.
  
- The `grep` builtin has the following advantages over `ripgrep`:
  - Is permission-aware and workspace-aware.
  - Returns results in a shape that's better for the model.

Under the hood tools like `ripgrep` are still used by the agent, specialized tools are like wrappers that adapt those tools to work in better terms with the agent.


### Custom tools

Every OpenCode custom tool comes from a plugin.

Custom tools are required only for specific project actions for which the agent does not provide a builtin. Providing a plugin for these avoid forcing the agent to reinvent the same script every time it needs that action. 

Defining a new tool for a project/repo just means adding a small plugin file under `.opencode/plugins/`.























