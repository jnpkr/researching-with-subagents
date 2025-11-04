# Researching with Sub-agents

A Claude Code skill that enforces using sub-agents for all research tasks to preserve context and ensure proper source citation.

**Created using the `writing-skills` methodology from [github.com/obra/superpowers](https://github.com/obra/superpowers)**

## What This Skill Does

This skill prevents Claude from doing research directly (burning context unnecessarily) and instead enforces dispatching sub-agents for all documentation lookups, API references, and information gathering tasks.

**Key benefits:**
- **50-100x context savings** - Sub-agents don't consume your main conversation context
- **Proper source citation** - All research includes explicit source attribution
- **Strict failure handling** - No automatic fallbacks or assumptions when sources fail
- **Technology-agnostic** - Works for any library, framework, or technology

## When to Use

The skill automatically activates when you need to:
- Look up library/framework documentation
- Research best practices or patterns
- Investigate how a technology works
- Find API references or syntax
- Search for error messages or solutions
- Compare technologies or explain concepts

## The Iron Law

```text
NO DIRECT RESEARCH. ALWAYS USE SUB-AGENTS.
```

This skill actively prevents rationalizations like:
- "It's just a quick question"
- "I probably know this already"
- "No time to spawn a sub-agent"
- "Let me check existing code instead"

## Research Hierarchy

1. **Context7 MCP** - For known libraries/frameworks (Payload CMS, Next.js, React, etc.)
2. **WebSearch** - Only when technology isn't in Context7
3. **WebFetch** - For specific URLs from search results or user-provided

**Strict failure protocol:** When a source fails (auth error, 404, rate limit), sub-agents STOP and report back. No automatic fallbacks or workarounds.

## What's Excluded

The skill includes narrow exceptions for:
- **Common knowledge** - Basic shell commands, universal programming fundamentals
- **Local debugging** - Reading code to locate errors (not to infer how frameworks work)
- **Meta-questions** - Questions about research methodology itself

## Testing Methodology

This skill was developed using Test-Driven Development for process documentation:
- **RED phase:** Baseline testing showed agents rationalized direct research under time/authority pressure
- **GREEN phase:** Skill written to address specific rationalizations
- **REFACTOR phase:** 5 edge cases tested, all loopholes closed

See `SKILL.md` for complete documentation including:
- Sub-agent instruction templates
- Common rationalizations table
- Red flags checklist
- Debugging vs research boundaries
