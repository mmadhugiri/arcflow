# Arc Flow

AI-powered design thinking prompts that guide you from idea to implementation-ready specifications.

## What is this?

Arc Flow provides structured prompts for AI agents (Claude, GPT-4, etc.) that facilitate product design sessions. The prompts guide the process from initial idea through to specifications that can be handed off to AI coding agents for implementation.

## Prompts

### Interactive Mode (`prompt-interactive.md`)

A collaborative, multi-phase design session where the AI facilitates and the user makes decisions at checkpoints.

**Best for:** When you want to explore options, make deliberate choices, and iterate on ideas.

**Phases:**
- Phase 0: Discovery & Foundations (problem, users, mission)
- Phase 1: Problem Framing & Risk Assessment
- Phase 2: Design & Definition (concepts, MVP, features, UX)
- Phase 3: Specification (Product, UX, Technical specs)

**Output:** A Specification Package with three specs (Product, UX, Technical)

**Usage:**
1. Start a new conversation with your AI assistant
2. Paste the contents of `prompt-interactive.md`
3. Follow the facilitator's prompts through each phase

### Autonomous Mode (`prompt-autonomous.md`)

A hands-off mode where the AI takes initial context and generates complete specifications without interaction.

**Best for:** When you have a clear vision and want specs quickly without back-and-forth.

**Input required:**
- **The Idea** — What you want to build (include specific mechanisms and approaches)
- **The User** — Who it's for
- **The Why** — Why you're passionate about it (reveals domain expertise)
- **Technical Context** (optional) — Platform preferences, constraints

**Output:** Two documents:
1. `specs-[project].md` — Human-friendly specification for stakeholders
2. `specs-[project]-agent.md` — Agent-friendly implementation brief for AI coding agents

**Usage:**
1. Start a new conversation with your AI assistant
2. Paste the contents of `prompt-autonomous.md`
3. Provide your initial context (idea, user, why, tech preferences)
4. Receive both specification documents

## Key Features

### Strategic Extraction

The prompts are designed to **preserve novel mechanisms** from your input, not normalize them into conventional patterns. If you describe a "hub-based pickup model" or "threshold-based ordering," that's treated as a core strategic choice, not something to simplify away.

### Dual Output Format

The autonomous mode generates two complementary documents:

| Document | Audience | Format |
|----------|----------|--------|
| Human Spec | Founders, designers, investors | Prose, tables, personas, rationale |
| Agent Spec | AI coding agents | YAML, TypeScript interfaces, code blocks |

### Implementation-Ready

Specifications include:
- Data models with exact field names and types
- API/Cloud Function contracts with request/response/errors
- File structure recommendations
- Build sequence with dependencies
- Security rules
- Gotchas and edge cases
- Test scenarios

## Tips

1. **Be specific about mechanisms** — If you have a novel approach (hub-based pickup, threshold ordering, etc.), describe it explicitly. The AI will preserve it.

2. **Include your "why"** — Your domain expertise often reveals strategic insight that should inform the product.

3. **Specify tech preferences** — If you want Firebase, say so. If you need to integrate with specific APIs, mention them.

4. **Review Strategic Choices** — The output documents your extracted strategic choices. Validate these before implementation.

## License

MIT
