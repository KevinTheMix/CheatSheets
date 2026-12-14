# GitHub Copilot

GitHub's AI development platform and agent runtimes, connecting IDE/CLI experiences to supported language models and tools.

## Quick Tips

* Use *Generate Commit Message* in VS Code
* In VS Code, setting *Chat: Default Configuration* controls default mode & permissions for new chats
* Context/customizations are normally scoped to the current folder/workspace (discovery can be enabled for monorepos)
* **Try asking agents to work as experts** (which they are), as that apparently activates deep neurons and surfaces their expertise
* GPT is supposedly better for functional specs, Claude for architecture/technical specs (but model strengths and availability evolve)
* Workspace customizations are commonly stored under *.github/* and committed for the team; personal Agent Host customizations use harness-specific folders such as *~/.copilot/*, while Local prompts/instructions can live in the VS Code profile
* [Awesome Copilot](https://github.com/github/awesome-copilot) = community-driven collection of agents, instructions and skills

## Glossary

* **Agent Host** (AH) = process owning agent sessions & running harnesses (Copilot, Claude, Codex), independently of clients (VS Code, JetBrains plugin)
  * Local, remote (SSH/Tunnel/WSL) or Dev Container; talks to clients via the open Agent Host Protocol (AHP)
  * `code agent host` = start a standalone host
* **Agent Mode**
  * *Agent* = default agent
  * *Ask* = no access to certain tools (eg agent, edit)
  * *Plan*
* **Custom agent** = reusable Copilot role/persona (eg *architect/product owner*) combining instructions, tools, sub-agent access and optionally a model, usually stored as an *.agent.md* file
  * Optional YAML frontmatter can configure name, description, agents (which subagents may be spawned), **tools** (omitted => all default tools), **model** and harness-specific options such as reasoning effort
  * A parent agent can delegate to sub-agents; communication between related agents depends on the harness, available tools and configuration
  * A subagent inherits the parent's agent/model/tools unless you point it at a custom agent
* **Hook** = lifecycle command in *.github/hooks/* or *~/.copilot/hooks/* (`sessionStart`, `userPromptSubmitted`, `preToolUse`, `postToolUse`, `agentStop`, `sessionEnd`)
  * Runs any command (`command`/`bash`/`powershell`/`exec`) or HTTP POST with `stdin` JSON, non-zero exits are skipped except `preToolUse` commands which fail-closed (timeouts fail-open)
  * `stdout` JSON (`{}`/empty = default): `preToolUse` (`permissionDecision` `allow`/`deny`/`ask`, `permissionDecisionReason`, `modifiedArgs`) & `postToolUse` (`modifiedResult`, `additionalContext`)
* **Instruction** = Copilot *.md* file applied globally, by file pattern, by task relevance or when attached manually (eg *.github/copilot-instructions.md* or **.instructions.md*)
* **Plugin** = installable Copilot bundle of customizations such as skills, agents, hooks and MCP integrations
* **Prompt file** = reusable Copilot *.prompt.md* prompt invoked manually; supported by the Local harness (deprecated in favor of skills for Agent Host sessions)
* **Sandboxing** = security mechanism that limits what an AI agent can access or modify on your machine while it runs commands
* **Slash command** = Copilot command entered with `/`; it may invoke a built-in action, prompt or skill (eg `/create-agent` and `/yolo` are commands, not skills)
* [Space](https://docs.github.com/en/copilot/concepts/prompting-and-context/spaces) = curated context (repos, code, PRs, issues, notes, images, uploads) that grounds Copilot Chat answers on GitHub, shareable with team/public
  * GitHub sources stay in sync, usable from an IDE via GitHub MCP server
* [Tool](https://code.visualstudio.com/docs/agents/reference/tools-reference) = toggable agent capability, of 3 types:
  * *Built-in* = provided by VS Code/Copilot (eg access devtools, browse web, `edit` files/folders, execute code, manage todo, read, search, `agent` toolset to delegate tasks to subagents)
  * *MCP* = provided by a Model Context Protocol server (eg Pylance MCP Server, GitHub, Playwright, databases, external APIs)
  * *Extension* = contributed by a VS Code extension (eg Container Tools, Python)

## Visual Studio Code

* `Ctrl + I` = Inline Chat
* `Ctrl + Alt + I` = Chat
* `Ctrl + Alt + Shift + L` = Quick Chat
* `Ctrl + Shift + A` = Agents Window (all cross-repository manual chat agent sessions)
* `Ctrl + Shift + I` = switch to Agent mode
* Use the Command Palette or configure a keybinding for the Agents Window and switching agent roles; bindings can vary by version/profile

### Chat (IDE-integrated)

* `Alt` = toggle **Send to New Chat**
* `Ctrl + :` = **Add Context…** to attach extra information (eg file/folder, instruction, screenshot, source control, lint problems, chat session, PR, tools)
* `Ctrl + ;` = **Set Agent** to select mode (Agent/Ask/Plan)
* `Ctrl + I` = **Dictate** to speech-to-text
* `Ctrl + N` = New Chat
* `Ctrl + Alt + ;` = **Models** (use *Auto* to get a 10% discount)
* `Ctrl + Alt + B` = hide secondary side bar (closes chat panel)
* `Ctrl + Shift + Enter` = **Send to New Chat**
* **Configure Model** = configure effort (Balance/Efficiency/Intelligence)
* **Configure Tools…** = enable/disable tools (built-in, MCP, extension) grouped by source; applies globally to all chat sessions using the default agent
  * Custom agents and skills can further restrict their own tools
* **Set Session Target** or **Delegate Session** = choose which agent harness runs the session and where its tools operate
  * *Local* = runs in the VS Code extension host, on the current workspace; needed for VS Code built-in/extension tools or a model configured in VS Code
  * *Copilot* = runs in the Agent Host (local machine, remote host, or Dev Container); default for general coding tasks, background sessions, Copilot-specific capabilities
  * *Claude* = runs Anthropic's Claude Code harness, for Claude-specific capabilities, slash commands & permission modes; execution location depends on the selected host/environment
  * *Codex* = runs OpenAI's Codex harness, for Codex-specific capabilities; execution location depends on the selected host/environment
  * *Cloud* = delegates to a provider's remote infrastructure against a GitHub repo, returning a Pull Request; for well-scoped independent tasks
* **Set Permissions**
  * *Default* = ask
  * *Allow All* = auto-approve all tool calls and retry on errors
  * *Autopilot* (Preview) = auto-approve all tool calls and continue until task is done
* **Session Info** (credit cost), **Context Window** (% before compaction), **System** (instructions/tools), **User Context** (messages/files/tools), **Compact Conversation**

## Copilot CLI

* Terminal AI agent (`copilot`) to answer questions, write/debug code & interact with GitHub.com (eg make changes & create a pull request)
* `copilot --yolo` = start a Copilot CLI session with all permissions pre-approved (OS permissions, policies, explicit deny rules and sandboxing can still restrict it)

* `/fleet` = enable parallel sub-agents
* `/init` = explore a repository then initialize/customize its AI capabilities (eg create/update an *AGENTS.md* file)
* `/mcp` = manage MCP server configuration
  * `disable`/`enable` = disable/re-enable a server
  * `list` = server list
  * `reload` = reload all server configurations
  * `show` = show details for a server
* `/remote <on|off>` = access sessions remotely (eg from phone)
* `/sandbox (policy)`

## Customization Prompts

* Generate multiple sub-agents for architecture, development, functional (product owner), an orchestrator (via prompts or `/create-agent` command in Local agent session)
* Evaluate harness load = *I feel like I've overconfigured my harness with too many instructions & tool definitions, but I've cleaned up lots of them. Since this is the first prompt of a new discussion, can you tell me whether we're leaning on the heavy side for new context?*

* Generate project-wide instructions in *.github/copilot-instructions.md* and other relevant documentation files (personal always-on Copilot instructions use *~/.copilot/copilot-instructions.md*):

    Help me setup the global copilot instruction file for my project
    My documentation will be located in a dedicated folder
    After every prompts, you MUST make sure that:
      The documentation is up to date
      The backlog is up to date
      Write an evolution log of all we have done
      Have full and detailed implementation notes
      Our copilot global instruction are up to date

For something you'd repeat, encode the orchestration in a .github/agents/*.agent.md coordinator instead of re-typing the prompt:

    ---
    name: Todo Orchestrator
    description: Fans a todo list out to parallel subagents
    tools: ['agent', 'edit', 'search', 'read', 'runCommands']
    agents: ['Implementer', 'Reviewer']
    ---
    Given a list of independent todo items, run each item as its own parallel subagent
    so contexts stay isolated. Do not do the work yourself. Give each subagent a
    self-contained task description and the expected output shape. When all return,
    synthesize a single summary and flag conflicting file edits.
