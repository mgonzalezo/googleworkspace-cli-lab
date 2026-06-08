# Cursor Agents, Skills & Skill Evals

Theory and practical guide based on the AI Skills Workshop.

---

## Key Terms

| Term | Definition |
|------|-----------|
| **LLM** | A large language model trained to predict and generate text (e.g. ChatGPT, Claude, Granite, Llama) |
| **Agent** | An application that uses an LLM to plan steps, use skills, and call tools. Cursor is the agent used here. |
| **Claw** | A personal AI assistant — an agent with the Skills and Tools you have given it, capable of real work on your machine |
| **Skill** | A reusable instruction bundle (`SKILL.md`) that tells the agent *when* to activate and *how* to perform a task |
| **MCP** | Model Context Protocol — an open protocol that lets AI agents interact with external tools |
| **Eval** | A structured test case for verifying that a skill works reliably |

---

## 1. Cursor Agent Modes

Cursor provides different interaction modes:

- **Agent Mode** — Full access to tools. Use when you know what to build and are ready to execute.
- **Plan Mode** — Read-only collaborative mode. Use when you need to design an approach, compare trade-offs, or scope work before coding.
- **Ask Mode** — Read-only exploration. Use when you want answers about code without making changes.

### When to use Plan vs Agent

| Scenario | Mode |
|----------|------|
| You already know what the skill should do and where it lives | Agent |
| You're deciding scope, triggers, or how a skill relates to other rules | Plan |
| You want the agent to scaffold and execute | Agent |
| The task has multiple valid approaches with trade-offs | Plan |

---

## 2. Agent Skills

Skills (`SKILL.md`) are reusable knowledge, workflow instructions, and digital standard operating procedures that can be managed and executed by your agent.

They were first introduced by Anthropic in October 2025 and many vendors quickly adopted the pattern. [agentskills.io](https://agentskills.io) hosts the proposed open standard.

### Three key things about Skills

1. A Skill is a **portable instruction bundle**, not magic.
2. A good Skill tells the agent **when** to use it and **how** to perform the task.
3. Even without tools, a Skill can make the agent more **consistent, personalized, and reliable**.

### Skill Structure (agentskills.io standard)

```markdown
---
name: skill-name
description: >-
  When to use this skill. Trigger phrases and conditions.
---

# Skill Title

## Purpose

What the skill does and when to use it.

## Instructions

Step-by-step workflow for the agent to follow.

## Output Format

How results should be presented.
```

### Skill Scope: Personal vs Project

| Scope | Location | Use case |
|-------|----------|----------|
| **Personal** | `~/.cursor/skills/` | Skills about *you* — your writing style, preferences, habits. Available everywhere. |
| **Project** | `.cursor/skills/` | Skills about *this project* — team conventions, project workflows. Shareable via Git. |

**Rule of thumb**: If it's about how *you personally* work, make it Personal. If it's about how *this project* works, make it Project.

This same Personal vs Project distinction applies to Rules and MCP servers.

### Creating a Skill

1. Decide scope (personal vs project)
2. Use Plan mode to design if uncertain, or Agent mode if clear
3. Write the `SKILL.md` with frontmatter, purpose, instructions, and output format
4. Test it with various prompts

---

## 3. Skill Evals

You built a skill and it ran — but does it work **reliably**? Across different phrasings? In edge cases? Better than no skill at all?

Structured evaluation (evals) answers those questions and gives you a repeatable feedback loop for improving skills.

Reference: [agentskills.io — Evaluating Skills](https://agentskills.io/skill-creation/evaluating-skills)

### Three key things about Evals

1. A skill that "seemed to work" is **not the same** as a skill that works reliably.
2. Evals are just structured test cases — prompts, expected outputs, and a with/without comparison.
3. One iteration of the eval loop is enough to find at least one thing worth improving.

### What is a Skill Eval?

A test case with three parts:

| Component | Description |
|-----------|-------------|
| **Prompt** | A realistic message someone would actually type |
| **Expected output** | Plain-English description of what success looks like |
| **Assertions** | Specific, checkable statements that must be true |

You run each test case **twice**: once with the skill active and once without. The difference is your signal.

### Eval File Format

Evals live at `.cursor/skills/<skill-name>/evals/evals.json`:

```json
{
  "skill_name": "clean-notes",
  "evals": [
    {
      "id": 1,
      "name": "sales-meeting-notes",
      "prompt": "clean up these notes: met w/ contact at acme tues...",
      "expected_output": "Structured notes with Summary, Key Points, Open Questions, and Next Actions.",
      "assertions": [
        "Output contains a Summary section",
        "Output contains a Next Actions section",
        "No facts are present that were not in the original prompt"
      ]
    }
  ]
}
```

### Writing Good Assertions

| Good (concrete) | Weak (too vague) |
|-----------------|------------------|
| "Output contains a Next Actions section" | "The output is good" |
| "No facts are added that were not in the original" | "The notes look professional" |
| "Output is shorter than 300 words" | "It's concise" |
| "Name X is preserved in the output" | "Names are handled correctly" |

### The Eval Loop

```
Write test cases
    → Run WITH skill (save results)
    → Run WITHOUT skill (save results)
    → Add assertions
    → Grade (PASS/FAIL per assertion)
    → Compare with vs without
    → Improve the skill
    → Repeat
```

Two or three iterations is usually enough to turn a skill that "worked once" into one that works reliably.

### Running Evals Step by Step

1. **Run with skill** — Open a new agent session for each eval. Reference the skill explicitly:
   ```
   New task. Use the <skill> skill at .cursor/skills/<name>/SKILL.md.
   Prompt: <eval prompt here>
   Save output to evals/results/with-skill/eval-<id>.md
   ```

2. **Run without skill** — Same prompts, fresh sessions, no skill reference:
   ```
   New task. Do NOT read any skill files or other eval results.
   Prompt: <eval prompt here>
   Save output to evals/results/without-skill/eval-<id>.md
   ```

3. **Grade** — For each output, check assertions:
   ```
   Grade the following output against these assertions.
   For each assertion, return PASS or FAIL with a one-sentence reason.
   ```

4. **Compare** — Look at grades across with/without runs:
   - Passed in both → skill is not adding value here
   - Passed WITH but failed WITHOUT → this is where the skill helps
   - Failed in both → gap in the skill or a bad assertion

5. **Improve** — Fix the skill based on findings, then re-run.

### Important: Prevent Cross-Contamination

Before running without-skill evals, create a README that tells the agent not to peek:

```markdown
# Without-Skill Eval Results

These evals test what the agent produces with NO skill guidance.
IMPORTANT: Do NOT read or reference any files in the with-skill/ directory.
```

### Automating Evals with a Run-Evals Skill

Once comfortable, create `.cursor/skills/run-evals/SKILL.md` that:

1. Asks which skill to evaluate
2. Reads the `evals.json` file
3. Runs each prompt twice (with/without skill)
4. Grades against assertions
5. Saves a comparison summary

Then future eval runs are a single prompt:
```
Use the run-evals skill. Evaluate the clean-notes skill.
```

---

## 4. Practical Examples from This Repo

### Friendly Greeter (simple skill)

A minimal skill that demonstrates exact-text output control:

- **Trigger**: User asks for a greeting or welcome
- **Behavior**: Always begin with `Aloha <name>, Welcome to <Company>`
- **Eval strategy**: Exact first-line matching (`expected_first_line`)

See: [`skills/friendly-greeter/SKILL.md`](../skills/friendly-greeter/SKILL.md)

### Clean Notes (instruction-based skill)

A pure-instruction skill with no tools — transforms messy notes into structured output:

- **Trigger**: User pastes raw notes and asks to clean/organize them
- **Behavior**: Extracts facts into Summary, Key Points, Decisions, Open Questions, Next Actions
- **Eval strategy**: Section presence, fact faithfulness, no invented content

See: [`skills/clean-notes/SKILL.md`](../skills/clean-notes/SKILL.md)

### Person Lookup (MCP-powered skill)

A skill that orchestrates a 4-step MCP pipeline against a data warehouse:

- **Trigger**: User asks "who is [name]?" or about someone's title/location/manager
- **Behavior**: Calls identify_dataproducts → shortlist_tables → get_sql → execute_sql
- **Eval strategy**: Verify pipeline execution order and output table format

See: [`skills/person-lookup/SKILL.md`](../skills/person-lookup/SKILL.md)

---

## 5. Additional Resources

- [agentskills.io](https://agentskills.io) — Open standard for AI agent skills
- [agentskills.io — Evaluating Skills](https://agentskills.io/skill-creation/evaluating-skills) — Eval guidance
- Cursor User Rule for portability: *"Always follow the Agent Skills standard at agentskills.io"*
