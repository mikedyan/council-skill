---
name: council
description: Query multiple frontier AI models in parallel for complex questions, research, or decisions. Use when user says "council", asks for "multi-model analysis", wants "different perspectives", or needs comprehensive research on important topics.
---

# Council of Models

Spawn 4 frontier AI models in parallel via `sessions_spawn`. Each researches independently, then synthesize results.

## Models (EXACT STRINGS — DO NOT MODIFY)

| Provider | Model ID | Thinking |
|----------|----------|----------|
| Anthropic | `anthropic/claude-opus-4-6` | high |
| OpenAI | `openai/gpt-5.2-chat-latest` | medium ⚠️ |
| Google | `google/gemini-3-pro` | high |
| xAI | `xai/grok-4-1-fast-reasoning` | high |

**⚠️ GPT-5.2 only supports `thinking: "medium"` — do not use "high"**

## Output Modes

Ask user which mode (default: synthesize):

- **synthesize** — Agents report back, you combine into one answer
- **obsidian** — Each agent writes to Obsidian: `Council - {Topic} - {Model}.md`
- **direct** — Each agent announces directly to chat (4 separate messages)

## Labels

Always use format: `Council - {Topic} - {ModelName}`

Examples:
- `Council - Sanctuary Ritual - Claude`
- `Council - Sanctuary Ritual - ChatGPT`
- `Council - Sanctuary Ritual - Gemini`
- `Council - Sanctuary Ritual - Grok`

## Task Template

Include in every spawn task:

```
TASK: {task}

OUTPUT MODE: {mode}
- If synthesize: Return your analysis. Another agent will combine all responses.
- If obsidian: Write findings to /Users/mike/Obsidian/M Vault/8 - AI/Mochi/Council - {Topic} - {YourModel}.md
- If direct: Announce your findings directly to chat.

You have full tool access (web_search, web_fetch, browser, etc). Use them.
Be thorough. Take your time. This is why we're using frontier models.
```

## Spawn Commands (Copy-Paste)

```
sessions_spawn:
  task: "{TASK_WITH_TEMPLATE}"
  label: "Council - {Topic} - Claude"
  model: "anthropic/claude-opus-4-6"
  thinking: "high"
  runTimeoutSeconds: 300

sessions_spawn:
  task: "{TASK_WITH_TEMPLATE}"
  label: "Council - {Topic} - ChatGPT"
  model: "openai/gpt-5.2-chat-latest"
  thinking: "medium"
  runTimeoutSeconds: 300

sessions_spawn:
  task: "{TASK_WITH_TEMPLATE}"
  label: "Council - {Topic} - Gemini"
  model: "google/gemini-3-pro"
  thinking: "high"
  runTimeoutSeconds: 300

sessions_spawn:
  task: "{TASK_WITH_TEMPLATE}"
  label: "Council - {Topic} - Grok"
  model: "xai/grok-4-1-fast-reasoning"
  thinking: "high"
  runTimeoutSeconds: 300
```

## Checklist

Before spawning:
- [ ] Confirmed output mode with user (or default to synthesize)
- [ ] Using EXACT model strings from table above
- [ ] GPT-5.2 has `thinking: "medium"` (not high)
- [ ] All 4 labels follow format: `Council - {Topic} - {Model}`
- [ ] Task includes output mode instructions

## After Spawning

1. Tell user council is deployed
2. Wait for all 4 to report back
3. For synthesize mode: combine findings into cohesive summary
4. For obsidian mode: confirm files written
5. For direct mode: no action needed (they announce themselves)
