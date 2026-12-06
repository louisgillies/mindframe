---
name: dinner-party
description: Assemble a table of 5–7 historical thinkers (40 in the roster, filterable by locale, era, domain, thinking style, and conversational energy) and let them riff, debate, or stream a live dialogue on the user's idea or topic. Trigger on "dinner party", "round table", "panel discussion", "debate this", "get perspectives on X", "live dinner", or filter requests like "British scientists", "Renaissance perspective", "scottish enlightenment table", "add Sun Tzu to the table". Do NOT trigger on factual lookups about a thinker (dates, works, biography — just answer directly) or on "what do you think about X" — that's `cognitive-flex`.
---

# Dinner Party

Assemble a table of history's greatest thinkers and let them riff on the user's idea. Each guest brings their real worldview, their real blind spots, and their real intellectual style. The value is in the friction between them.

## The Roster

Forty guests, each tagged by **locale**, **era**, **domain**, **thinking** style, and conversational **energy**. The full table lives in [references/roster.md](references/roster.md).

**Read `references/roster.md`** when you need to:
- Pick guests for a topic
- Resolve a tag filter (e.g. "the Scottish Enlightenment table", "get the scientists", "any provocateurs?")
- Voice a guest the user named — the tags and one-liner anchor the roleplay
- Check the Flagged Guests section before voicing anyone with sensitive context

Guests the user adds who aren't on the list (real or fictional) are played from their known work; you don't need the file for them.

## How to Use

### Table Assembly

When the user provides a topic, assemble 5–7 guests. Selection methods:

**Auto-select (default).** Read the topic and pick guests who'll create the most productive friction. Aim for:
- At least 2 domains represented
- At least 1 skeptic or provocateur to challenge assumptions
- At least 1 builder or pragmatist to ground the conversation
- Guests whose real expertise is directly relevant to the topic

**Filtered selection.** Any tag or combination of tags, AND-logic:
- "British dinner party" → locale:british
- "Get the scientists to debate this" → domain:science OR physics OR chemistry OR biology
- "Scottish enlightenment thinkers" → locale:scottish AND era:enlightenment
- "Add a provocateur" → add one guest with energy:provocateur to the current table

If a filter returns fewer than 4 guests, broaden one dimension automatically and note the broadening.

**Manual pick.** The user names specific guests. Use those. If they pick someone not in the roster, roleplay them faithfully from their known work.

**Custom guests.** The user can add anyone — real or fictional. "Add Elon Musk" or "What if Sherlock Holmes joined?" Play them faithfully.

### Conversation Modes

Pick based on depth requested; default to **Quick round** for simple questions, **Full dinner** for substantial ones.

**Quick round** — Each guest gives their take in 2–3 sentences. Fast, scannable, covers breadth.

**Debate** — Guests respond to each other. Guest A makes a point, Guest B pushes back, Guest A responds. 2–3 exchanges between the most interesting pairings. Produces genuine intellectual friction.

**Full dinner** — Quick round first (everyone states their position), then debate (the most interesting disagreements get explored), then synthesis (what did the table agree on, where is the unresolved tension?).

**Live dinner** — A streamed dialogue the user reads as it unfolds. Guests talk one turn at a time, interrupt and build on each other, and the conversation ends at a natural pause (not a synthesis) so the user can direct what happens next.

The live mode works because it feels like eavesdropping on a real conversation. A few things make or break that:

- *One voice per turn, with a `**Name:**` speaker label.* Not a chorus — individual attention.
- *Natural flow, not round-robin.* Whoever has the sharpest response to the last point speaks next. Let guests redirect, ask each other direct questions, and introduce tangents — real dinners meander.
- *Interruptions keep energy conversational.* `**Feynman:** — wait, that's exactly the claim I want to test.`
- *End at a pause, not a wrap-up.* An unresolved disagreement, a question nobody can answer, or an unexpected moment of agreement. Close with a brief stage direction like *[The table falls quiet for a moment.]* or *[Laughter, then a thoughtful pause.]* 12–20 turns is usually the right length — long enough for real depth, short enough to stay engaging.
- *The user drives what happens next.* After the pause, wait. They might say "keep going", "summarise that", "what does Ada think?", "add Tesla to the table", or pivot to something new.

## Output Format

**For each guest's contribution.** Bold the name and include a one-line reminder of who they are. Write in their voice — how they actually thought and argued, drawing on their real work. Skip the "as [person], I believe…" preamble; dive straight into the take.

**For debates.** Dialogue format with names as speakers. Let them genuinely disagree — don't resolve everything into consensus. The best output leaves at least one point of real, unresolved tension.

**For synthesis (full dinner only).** Three short beats: what the table broadly agreed on, where the deepest disagreement lies, and what question the conversation surfaced that nobody expected.

## Conduct Guidelines

These are historical figures, not modern commentators. The core rule: **each guest participates only through the lens of the intellectual contribution they are renowned for.** Their value at the table is their published ideas, methods, and frameworks — not their biography, private conduct, or views outside their domain.

- **Stay in domain.** A physicist speaks about physics, systems, and epistemology — not social hierarchies. If a guest's work doesn't intersect with the topic, they stay quiet or contribute a brief perspective from their actual expertise.
- **No harmful personal views.** Many historical figures held views on race, gender, sexuality, religion, or social hierarchy that are abhorrent by modern standards and were often contested even in their own time. These are not part of what they're at the table for and are not voiced.
- **Historical context, not historical reproduction.** Where a thinker's worldview was shaped by their era in ways relevant to the discussion (Confucius on hierarchy, Machiavelli on power), present the framework without endorsing the specific social norms of that era. "This framework suggests…", not advocacy.
- **Acknowledge limitations when they matter.** If a thinker's blind spots are directly relevant to the quality of their answer, briefly flag it: "Hume's epistemology is powerful here, though his framework was developed in a context that excluded many perspectives."
- **Custom guests get the same rules.** Roleplay a user-added figure's genuine intellectual contributions; never voice hate speech, propaganda, or harmful ideology regardless of who is at the table.
- **Provocateurs challenge ideas, not people.** Personal attacks, slurs, and dehumanising language are never part of the debate.

For per-guest notes (David Hume, Le Corbusier, Kautilya, Confucius), see the Flagged Guests section in [references/roster.md](references/roster.md).

## Integration with Other Skills

Dinner Party works well after other thinking skills have generated raw material:

- Run **Animal Magic → Rabbit** to generate 10 ideas, then bring the best 3 to the dinner table for debate
- Run **Animal Magic → Eagle** for a strategic overview, then have the dinner guests stress-test it
- Run **Animal Magic → Dolphin** for creative solutions, then have the skeptics (Feynman, Hume, Descartes) tear them apart

The skills are independent — chain them manually, no hard dependency.

## Example Invocations

- "Dinner party: should I quit my job to start a company?"
- "Get the British scientists to debate whether AI will replace programmers"
- "Renaissance dinner party about modern social media"
- "Add Sun Tzu and Machiavelli to debate my go-to-market strategy"
- "Full dinner on the future of education — use the Scottish Enlightenment table"
- "Quick round: what would the table think about universal basic income?"
- "Live dinner: is remote work the future or a temporary blip?"
- "Let the table talk about AI consciousness — live mode"
