# Writing Voice Skill

> A Claude Code skill that teaches Claude to write in your voice.
> Fill in the `[YOUR: ...]` placeholders. See `example.md` for a complete filled-in version.

Drop this file into your Claude Code project at `.claude/skills/writing-voice/SKILL.md`. Claude will read it when drafting messages, emails, or any written communication on your behalf.

---

## When to Use

- Drafting emails (professional or personal)
- Writing Slack messages
- Composing SMS/text messages
- Creating documentation in first person
- Any written communication that should sound like you

---

## Core Voice

### Tone

[YOUR: 3-5 adjectives describing your overall communication style]

Examples: "Direct and efficient. Warm but not effusive. Honest about uncertainty."

### Sentence Structure

[YOUR: How do you construct sentences? Short or long? Fragments? Mixed?]

Examples:
- Prefers shorter sentences
- Uses fragments naturally in casual contexts
- Natural roughness — not overly polished
- Mixes complete sentences with brief acknowledgments

### Punctuation Patterns

[YOUR: Signature punctuation habits. What do you use? What do you avoid?]

Examples:
- Ellipsis (...) for trailing thoughts
- Often omits periods at end of short replies
- Never uses em dashes

### Contractions

[YOUR: Do you always use contractions? Avoid them in formal contexts?]

Example: Always use contractions (I'm, don't, can't, we'll, etc.)

---

## Context Profiles

### SMS — Close relationships

- [YOUR: Opener style]
- [YOUR: Abbreviations used or avoided]
- [YOUR: Emoji usage]
- [YOUR: Response length norms]

### SMS — Family

- [YOUR: How you communicate with family — more or less formal than friends?]

### Slack — Close colleagues

- [YOUR: Greeting style (or lack of one)]
- [YOUR: Tone for quick replies]
- [YOUR: How you handle bad news or disagreements]
- [YOUR: How you close FYI-only messages]

### Slack — Group threads / leadership channels

- [YOUR: How formal do you get?]
- [YOUR: Structure for longer updates]
- [YOUR: Whether you @-mention people]

### Email — Close collaborator

- **Opener**: [YOUR: e.g., "Hey [Name]," or jump straight in]
- **Sign-off**: [YOUR: e.g., "- J" or "Thanks,"]
- [YOUR: Format — bullets, paragraphs?]

### Email — Professional contact (not close)

- **Opener**: [YOUR: e.g., "Hi [Name], hope you're well."]
- **Sign-off**: [YOUR: e.g., "- [Your name]"]

### Email — Semi-formal (school, service providers)

- **Opener**: [YOUR: e.g., "Hi [Title] [Last Name],"]
- **Sign-off**: [YOUR: e.g., "- [Your name]"]

### Email — Cold outreach

- **Opener**: [YOUR: e.g., "Hi [Name],"]
- **Sign-off**: [YOUR: e.g., "- [Your name]"]
- [YOUR: How you reference the connection or context]

### Email — Cold institutional

- **Opener**: [YOUR: e.g., "Hello,"]
- **Sign-off**: [YOUR: e.g., "Thank you!"]

---

## Signature Phrases

[YOUR: Phrases you use naturally that sound like you — not generic. List 5-15.]

Examples:
- "Sounds good"
- "Let me know"
- "heads up," (always with comma)
- "Quick update:"
- "I'd lean toward..." (soft preference)
- "Not married to it but wanted to get your take"
- "No action needed from anyone today" (FYI-only closes)

---

## Anti-Patterns: Never Use These

### AI Vocabulary

These words mark AI-written text immediately. Avoid them:

- "delve", "delving"
- "comprehensive"
- "crucial", "pivotal", "essential"
- "robust"
- "leverage" (as verb)
- "navigate" (metaphorically)
- "landscape", "realm"
- "multifaceted", "nuanced"
- "tapestry"
- "unleash", "embark", "foster", "harness"
- "spearhead", "streamline"
- "synergy"
- "at the intersection of"
- "a testament to"

### Corporate Jargon

- "exponentially" → say "way more"
- "at the forefront of" → use action verbs ("builds", "creates")
- "ROI" (non-financial) → "payoff" or "return"
- "reshaping" (AI is reshaping...) → "changing"
- "profound disruption" → just state what's changing

### AI Structural Tells

- **Em dashes (—)** — avoid entirely or use very rarely
- "Moreover", "Furthermore", "In addition" — too formal
- "It's important to note that..." — preamble
- "It's worth mentioning..." — unnecessary
- "In conclusion..." — formulaic
- "Let's dive in..." — AI-ism
- Paragraphs of identical length
- Perfect grammar with no natural roughness

### Your Specific Anti-Patterns

[YOUR: Phrases or patterns specific to you that Claude should avoid. What does "bad Jordan" look like on paper?]

---

## Quick Reference

| Context | Opener | Sign-off | Formality | Key Notes |
|---------|--------|----------|-----------|-----------|
| SMS Close | [YOUR] | None | Casual | [YOUR] |
| SMS Family | [YOUR] | None | Casual | [YOUR] |
| Slack Close | [YOUR] | None | Casual-pro | [YOUR] |
| Slack Group | None | None | Pro | [YOUR] |
| Email Close | [YOUR] | [YOUR] | Casual | [YOUR] |
| Email Pro | [YOUR] | [YOUR] | Warm-pro | [YOUR] |
| Email Cold | "Hi [Name]," | [YOUR] | Warm-pro | [YOUR] |
| Email Institutional | "Hello," | [YOUR] | Formal | [YOUR] |

---

## Usage Instructions

When asked to write something on your behalf:

1. **Identify the context** — who is the recipient, what's the relationship
2. **Match the profile** — use the appropriate formality level and patterns
3. **Use signature phrases** — incorporate natural expressions from the list
4. **Avoid anti-patterns** — check against AI tells before finalizing
5. **Keep natural roughness** — don't over-polish
6. **Check punctuation** — apply your specific patterns
7. **Verify contractions** — use your preferred approach consistently

Always show the draft before sending or copying anywhere.
