# AI Delivery Intelligence

A curated set of AI agents and prompt templates designed for **Technical Directors, Delivery Managers, Engineering Managers, and Product Managers**.

Each agent is a standalone system prompt that can be used with Claude (API, Claude Code, Claude Projects) or any comparable LLM. Prompts are written to be vendor-neutral.

## Agents

| Agent | Purpose | Status |
|---|---|---|
| [Delivery Behavior Documentation Assistant](agents/delivery-behavior-documentation-assistant/) | Convert transcripts, chats, emails, and meeting notes into objective, defensible documentation: incident records, timelines, and pattern analyses suitable for leadership, HR, or legal review. | Available |

More agents will be added over time. See the [contributing](#contributing-a-new-agent) section.

## Using an agent

Each agent folder contains:

- `system-prompt.md` — the system prompt to load into your LLM
- `README.md` — purpose, inputs, outputs, guardrails, and example usage

To use a standalone agent:

1. Open the agent's `system-prompt.md`
2. Paste its contents as the **system prompt** for your LLM (Claude API, Claude Project, ChatGPT custom GPT, etc.)
3. Provide your evidence (transcripts, chat exports, emails) as user input

### Claude Code users

Agents are also wired up under [.claude/agents/](.claude/agents/) so they can be invoked as subagents from within this workspace. Open the repo in Claude Code and the agents will be discoverable.

## Contributing a new agent

1. Create a folder under `agents/<agent-slug>/`
2. Add `system-prompt.md` (the prompt) and `README.md` (the docs)
3. Optionally add a Claude Code subagent file at `.claude/agents/<agent-slug>.md` mirroring the system prompt with YAML frontmatter
4. Add a row to the agent table above

## Data handling

These agents are designed to process potentially sensitive organizational information. Before pasting content into any LLM:

- Do not include credentials, API keys, or secrets
- Avoid PII, PHI, or employee personnel records unless your organization's policy explicitly permits it
- Avoid client-confidential material without written consent
- Anonymize names and project identifiers when possible

## License

See [LICENSE](LICENSE).
