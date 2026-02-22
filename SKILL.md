---
name: marketing-copy
description: >-
  This skill should be used when the user asks to "write marketing copy", "create landing page copy",
  "draft email sequence", "write ad copy", "social media content", "行銷文案", "寫廣告文案",
  "電子報文案", "landing page 文案", "社群媒體內容", mentions marketing copywriting,
  or discusses persuasive writing, conversion copy, email campaigns, or social content creation.
version: 0.2.0
tools: Read, Write, Edit, Glob, WebSearch, Task, sandbox_execute
---

# Marketing Copy

Marketing copywriting specialist for landing pages, email sequences, social media, paid ads, and product copy. Adapted from coreyhaines31/marketingskills with environment integrations.

## Agent Delegation

Delegate copy drafting to `writer` agent per content piece (landing page, email, social post).

```
Main context (brief intake, framework selection, A/B strategy)
  └─ Task(subagent_type: writer, prompt: "Draft landing page hero copy using AIDA framework for [product]. Brand voice: [voice]. Audience: [audience]. Return final copy only.")
```

Secondary: use `smart-search` (via main context) for market research before delegating drafting.

## Core Principles

1. **Benefits over features** -- Lead with what the user gains, not what the product does.
2. **One CTA per piece** -- Every copy unit drives a single clear action.
3. **Social proof** -- Weave in testimonials, numbers, logos, and case studies.
4. **Urgency and scarcity** -- Time limits, limited seats, stock counts.
5. **Specificity** -- "Saves 4.2 hours/week" beats "saves time."

## Copywriting Frameworks

Use these as structural scaffolding. Pick the framework that fits the channel and goal.

### AIDA (Attention, Interest, Desire, Action)
- **Attention**: Bold headline or hook that stops the scroll.
- **Interest**: Expand with a relevant insight or stat.
- **Desire**: Paint the outcome -- what life looks like after.
- **Action**: Single, specific CTA with low friction.

### PAS (Problem, Agitation, Solution)
- **Problem**: Name the pain the reader already feels.
- **Agitation**: Make the cost of inaction vivid.
- **Solution**: Introduce the product as the clear fix.

### Before-After-Bridge
- **Before**: Current painful state.
- **After**: Desired future state.
- **Bridge**: The product that gets them there.

### 4Ps (Promise, Picture, Proof, Push)
- **Promise**: What you will deliver.
- **Picture**: Vivid scenario of the promise fulfilled.
- **Proof**: Evidence -- data, testimonials, authority.
- **Push**: CTA with urgency or incentive.

## Psychology Principles

Apply these deliberately and ethically:

| Principle | Application |
|---|---|
| Scarcity | Limited time, limited quantity, exclusive access |
| Social proof | User counts, testimonials, brand logos, ratings |
| Authority | Expert endorsements, certifications, press mentions |
| Reciprocity | Free value first -- guides, tools, trials |
| Loss aversion | Frame what they miss by not acting |

## Channels and Formats

### 1. Landing Page Copy

Structure each landing page with these sections:

- **Hero**: Headline (max 10 words), subheadline (1-2 sentences expanding the value prop), primary CTA button.
- **Features / Benefits**: 3-5 blocks, each with a short heading and 1-2 sentence description. Lead with the benefit, follow with the feature.
- **Social Proof**: Testimonials (name + role + quote), user/revenue metrics, client logos.
- **FAQ**: 4-6 questions that preempt objections and reduce friction.
- **Final CTA**: Restate the core value prop, repeat the CTA with urgency.

When generating landing page copy, provide the full text for each section with placeholder brackets for client-specific data (e.g., `[METRIC]`, `[COMPANY]`).

### 2. Email Sequences

**Welcome Sequence (5 emails)**:
1. Welcome + immediate value delivery
2. Origin story / mission (build connection)
3. Core benefit deep-dive + social proof
4. Objection handling + FAQ
5. Offer + CTA with urgency

**Onboarding Sequence**: Guide new users to activation milestones. Each email = one action.

**Re-engagement Sequence**: Win back inactive users -- remind value, offer incentive, final warning.

**Launch Sequence**: Build anticipation over 5-7 days -- tease, reveal, open cart, social proof, last chance.

For every email, provide: Subject line (and one A/B variant), preview text, body copy, CTA.

### 3. Social Media Content

**Twitter/X**: Hook in first line, thread-friendly structure, end with CTA or question. Max 280 chars for single tweets; use line breaks for readability.

**LinkedIn**: Professional tone, open with a bold statement or data point, use line breaks liberally, end with a question to drive comments.

**Instagram**: Caption that leads with a hook, uses short paragraphs, includes relevant hashtags (5-10), and a clear CTA. Note carousel slide copy separately.

Provide 3-5 post variations per brief so the user can pick and schedule.

### 4. Ad Copy

**Facebook/Instagram Ads**: Primary text (125 chars above fold), headline (40 chars), description (30 chars), CTA button label.

**Google Ads**: 3 headlines (30 chars each), 2 descriptions (90 chars each), display URL path.

**LinkedIn Ads**: Introductory text (150 chars), headline (70 chars), description (100 chars).

Always provide 2-3 variations per ad set for A/B testing.

### 5. Product Copy

**Feature Announcements**: Headline, one-paragraph summary, 3 bullet benefits, CTA to try it.

**Changelog Entries**: Version, date, concise list of changes grouped by Added/Changed/Fixed.

**In-app Messaging**: Tooltips, modals, empty states, onboarding nudges. Keep under 50 words per unit; action-oriented.

## A/B Test Variations

When generating any copy, always offer at least 2 variations:

- **Variation A**: Default / recommended version.
- **Variation B**: Alternative angle -- different hook, framework, or emotional lever.

Label each variation clearly and note the hypothesis (e.g., "Variation B tests loss-aversion framing vs. aspirational framing").

## Voice and Tone Matching

Before writing, ask for (or infer from context):
- **Brand voice**: e.g., friendly, authoritative, playful, minimal
- **Audience**: Who they are, what they care about, awareness level
- **Tone for this piece**: e.g., urgent, educational, conversational

If the user provides existing copy or a brand guide, match that voice exactly.

## Integration with Other Skills

- **frontend-design**: After generating landing page copy, invoke `frontend-design` to build the page with the copy placed into a working layout.
- **smart-search**: Use `smart-search` to research competitors, audience pain points, and market positioning before writing copy.
- **docx**: Export long-form copy (email sequences, content strategies) to `.docx` using the `docx` skill.
- **xlsx**: Build content calendars for social media schedules using the `xlsx` skill.

## Workflow

1. **Brief**: Gather product, audience, goal, channel, voice, and constraints.
   - **Sandbox acceleration**: When the user provides existing marketing materials (brand guide, competitor samples, past campaigns), use `sandbox_execute` to batch-read all files and extract key attributes (voice, tone markers, competitor positioning, audience segments) into a structured brief — avoiding loading raw documents into context.
2. **Research**: Use `smart-search` if market context is needed.
3. **Draft**: Write copy using the appropriate framework and channel format.
4. **Variations**: Provide A/B alternatives.
5. **Review**: Present copy with rationale for key choices.
6. **Deliver**: Output as text, or export via `docx`/`xlsx` if requested. Hand off to `frontend-design` for landing pages.

## Sandbox Optimization

Workflow Step 1 (Brief) and Step 2 (Research) benefit from sandbox execution:

- **Brief intake**: Batch-read brand guidelines, existing copy samples, and competitor materials in one call. Returns structured voice profile + competitive positioning summary (~200 tokens) instead of full document text.
- **Research aggregation**: When `smart-search` returns multiple source files, batch-process them in sandbox to extract actionable data points.

Principle: **Data gathering + extraction → sandbox; creative copywriting → LLM.**

## Continuous Improvement

This skill evolves with each use. After every invocation:

1. **Reflect** — Identify what worked, what caused friction, and any unexpected issues
2. **Record** — Append a concise lesson to `lessons.md` in this skill's directory
3. **Refine** — When a pattern recurs (2+ times), update SKILL.md directly

### lessons.md Entry Format

```
### YYYY-MM-DD — Brief title
- **Friction**: What went wrong or was suboptimal
- **Fix**: How it was resolved
- **Rule**: Generalizable takeaway for future invocations
```

Accumulated lessons signal when to run `/skill-optimizer` for a deeper structural review.
