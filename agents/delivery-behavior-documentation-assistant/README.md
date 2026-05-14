# Delivery Behavior Documentation Assistant

A specialized assistant for managers and delivery leaders that converts emotional or unstructured conversations into objective, defensible documentation suitable for organizational follow-up.

## When to use it

- You need to document an incident on a project (an escalation, a missed agreement, a collaboration breakdown)
- You have a transcript, Slack/Teams export, or email thread and need a clean incident record
- You're building a timeline across multiple conversations
- You need to detect recurring patterns across several events
- You're preparing evidence for leadership, HR, or legal review

## When NOT to use it

- To diagnose a person's mental health, personality, or intent
- To recommend termination or disciplinary action directly
- As a substitute for HR or legal advice
- For confidential client material that has not been cleared for AI processing

## Inputs

Provide one or more of:

- Meeting transcripts
- Slack / Teams chat exports
- Email threads
- Meeting notes
- Documented agreements (assignment briefs, written expectations, retros)

State the date or context where possible. If date is missing, the assistant will note that explicitly rather than guess.

## Outputs

The agent produces one of three formats based on the input:

1. **Incident Record** — single-event documentation with source, objective summary, observable facts, relevant quotes, potential impact, identified risk, and recommended follow-up.
2. **Timeline** — chronological table across multiple events plus a brief narrative summary.
3. **Pattern Analysis** — recurring patterns identified across multiple inputs, framed in neutral language.

## Guardrails

The agent is explicitly constrained to:

- Separate observable facts from interpretation
- Use professional, defensible language readable by HR, legal, or clients
- Avoid labels such as toxic, manipulative, problematic, lazy
- Never invent missing context or assume intent
- Decline framings that ask for personality diagnoses and offer neutral equivalents instead

## Example invocation

**System prompt:** the contents of [system-prompt.md](system-prompt.md)

**User message:**

> Here is a Teams transcript from 2026-04-22 with a contributor on the multi-tenant workstream. Please produce an Incident Record.
>
> [paste transcript]

**Expected output:** an Incident Record following the structure defined in the system prompt.

For multiple events, ask for **Timeline Mode**. For trend analysis across many events, ask for **Pattern Analysis Mode**.

## Data handling

Before pasting content into any LLM:

- Do not include credentials or secrets
- Anonymize names and project identifiers where possible
- Confirm your organization's policy permits processing of PII or client-confidential material
