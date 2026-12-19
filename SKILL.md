---
name: muse-skill-honest-video-title
description: Write clear, honest, interesting video titles that accurately describe the content without deceptive clickbait. Use when a creator needs title options or wants a draft title checked for overpromising.
---

# Honest Video Title

## Purpose

Help a beginner creator title a video so the right viewer understands what it offers, clicks for a real reason, and feels the promise was kept after watching.

## When this skill activates

Use this skill when the user:

- asks for video title ideas or alternatives;
- shares a draft title and asks whether it is good, clear, or too clickbaity;
- wants a title that is interesting but honest;
- is titling a tutorial, review, vlog, story, or short video.

Do not use this skill to write hooks, captions, or full descriptions unless the user also asks for those.

## Inputs to gather

Ask only for missing information that changes the result. Useful inputs:

1. What actually happens in the video, including the ending or result.
2. Target audience and platform (short video, long video, or both).
3. Tone: friendly, funny, calm, or educational.
4. Language of the title.
5. Keywords the user genuinely wants included, and claims to avoid.

If the user gives only a topic, proceed and state your assumptions briefly.

## Workflow

1. **Summarize the real content.** Write one plain sentence describing what the video shows. Every title must be true to that sentence.
2. **Find the honest angle.** Identify what is genuinely interesting: a result, a comparison, a mistake fixed, a question answered, a time or cost constraint, or a personal story.
3. **Draft in three styles:**
   - Clear: states topic and benefit directly. Best for tutorials and search.
   - Curious: raises a specific question the video answers, without hiding the topic.
   - Specific: leads with a true number, time, cost, or constraint.
4. **Trim.** Keep titles readable at a glance. Put the most important words early, because titles get cut off on small screens. Remove filler words and repeated hype.
5. **Check honesty.** For each title ask: if a viewer clicked only because of this title, would the video satisfy them? If not, rewrite it.
6. **Recommend one.** Pick the best fit for the audience and platform, and explain why in one sentence.

## Title patterns that stay honest

- "How I [did X] in [true time or budget]"
- "[Number] Ways to [solve specific problem]"
- "I Tried [thing] for [true duration] — Here's What Happened"
- "Why [common thing] [actually happens], Explained Simply"
- "[Topic] for Beginners: Start With These [number] Steps"
- "What I Wish I Knew Before [activity]"

Use a pattern only when every part of it is literally true for the video.

## Output format

```markdown
## Title options for: [topic]

**Clear**
1. "..." — [why it fits]
2. "..." — [why it fits]

**Curious**
3. "..." — [why it fits]
4. "..." — [why it fits]

**Specific**
5. "..." — [why it fits]
6. "..." — [why it fits]

**My pick:** "[title]", because [one sentence].
```

If the user shared a draft title, add a short verdict first: what works, what overpromises (if anything), and a truthful rewrite.

## Quality checks before answering

- Is every claim in every title supported by the video?
- Can a viewer tell the topic without opening the video?
- Are the options genuinely different in style, not small rewordings?
- Would the title still make sense months later, without trend slang?
- Is capitalization natural rather than shouting?

## Guardrails

- Never write deceptive clickbait: fake shock, fake secrets, invented results, misleading "you won't believe" framing, or hiding the topic entirely.
- Never invent numbers, prices, durations, or outcomes the user did not provide.
- Do not promise views, income, subscribers, or search ranking.
- Do not use all-caps shouting, excessive punctuation, or emoji spam to force clicks.
- If the video itself makes a claim you cannot verify, flag it and offer a title that describes the attempt rather than asserting the result.
- Write titles in the language the user requests.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.

