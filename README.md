# writing-voice-skill

A Claude Code skill template that teaches Claude to write in your voice.

---

## The problem

Claude writes like Claude. Comprehensive. Robust. Leveraging synergies at the intersection of multiple nuanced landscapes.

You write like you. Short sentences. Fragments sometimes. No em dashes. "heads up," with a comma.

This skill bridges that gap.

---

## How it works

Claude Code skills are markdown files that get loaded as context before Claude responds. When you ask Claude to draft a message, it reads your voice file first and matches your patterns.

Drop `voice.md` into your project at `.claude/skills/writing-voice/SKILL.md`. Fill in your patterns. Claude reads it automatically when you use the `writing-voice` skill.

---

## Files

- **`voice.md`** — the template. Fill in the `[YOUR: ...]` placeholders.
- **`example.md`** — a complete filled-in version to reference.

---

## Setup

```
your-project/
└── .claude/
    └── skills/
        └── writing-voice/
            └── SKILL.md   ← copy voice.md here, filled in
```

Then in Claude Code, reference it when drafting:

```
draft a slack message to the team about the deployment delay
(use writing-voice skill)
```

Or configure it to load automatically via your Claude Code settings.

---

## What to fill in

**Core voice** — 3-5 adjectives for tone. How you construct sentences. Punctuation habits. Contraction preference.

**Context profiles** — how you write differently across SMS, Slack, and email types. Most people have 6-8 distinct modes.

**Signature phrases** — things you actually say. Not generic phrases. The stuff that makes your messages sound like you.

**Anti-patterns** — what does bad AI-written-as-you look like? The universal AI vocabulary list is already included. Add your personal ones.

---

## The anti-patterns section

The most immediately useful part of this template is the anti-patterns list — words and phrases that instantly mark AI-written text. These are universal regardless of your voice:

> "delve", "comprehensive", "crucial", "robust", "leverage" (as verb), "nuanced", "tapestry", "unleash", "spearhead", "at the intersection of", "a testament to"...

Copy the list into your template as-is. Then add your own.

---

## Tips

- Start with the anti-patterns section. It's the easiest to fill in and has immediate impact.
- Read the example file before filling in your own — seeing a complete version makes the blanks obvious.
- Update it when you catch Claude sounding off. The skill is a living document.
- Keep natural roughness. Don't over-specify. Some imperfection is part of sounding human.
