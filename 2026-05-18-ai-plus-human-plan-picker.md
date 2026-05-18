---
date: 2026-05-18
status: draft
topic: ai-collaboration, design, plan-picker
char_count: 2270
session_context: bluehost find-your-fit plan picker build — final session, sales bar + viewport fixes
---

# AI wrote 90% of the code. I caught 100% of the mistakes that would have shipped.

## Post

Built a plan picker widget for Bluehost last week. AI wrote 90% of the code. I caught 100% of the mistakes that would have shipped.

A few specific ones, because abstractions don't help:

1. The cart links.

AI confidently wrote /api/v1.0/cart/packages/wpStarter for every plan. Looked right. Worked locally. Would have shipped a silent 1-year-term default in the cart while the page advertised 36-month pricing — a different price in cart than on the recommendation card. The fix was a query param: ?term=3y. The AI didn't know it existed because our internal docs said "term is set on the cart page, not the URL." I knew it from production. Without the catch, every visitor sees a price change at exactly the wrong moment.

2. The sales footer that wouldn't render.

I asked AI to make a "talk to sales" footer more visible without piling on more brand blue. Light grey: invisible. Warmer grey with deeper shadow: still invisible. After two failed iterations I told it: "any option other than blue?" That unlocked it. The right answer was tone inversion — flip the whole bar to dark navy. Same pattern Apple Pay and Stripe Connect use for their "talk to us" footers. AI knew the pattern. It didn't reach for it because I'd framed the brief as a hue problem ("less blue") instead of the actual contrast problem.

3. The redundancy I had to find myself.

When a secondary CTA wouldn't fit above the fold, AI started shrinking padding. I stopped it and looked. The header said "Find your fit" with a subtitle "Made just for you." The progress bar said "YOUR MATCH." Inside the body there was a "YOUR MATCH" eyebrow above the plan name. Same idea, three times. AI never flagged that. ~50px disappeared the moment I deleted the duplicates.

The pattern is consistent: AI generates faster than any human can. It also makes specific, plausible-looking mistakes — wrong params, wrong axis, missed redundancies — that another AI won't catch because the output looks correct in isolation.

The only mode that ships clean: experienced human + AI in tight feedback loops. AI alone is a sure-shot fail on any high-stakes surface. Not because it's dumb. Because it has no taste for what's actually wrong, only for what looks right.

Building more AI-assisted surfaces this year. None will ship without a human on the validation pass.

What's the last AI-generated thing you caught a real mistake in that the AI was sure was correct?

## Context

Final session of a multi-week build on the Bluehost "Find your fit" plan picker widget (internal codename: Plan Picker; user-facing: Find your fit). 5-path entry (Launch / Sell / Scale / AI / Agency), deterministic if/else recommendation, BFF Pattern B canonical-promo pricing, real cart URLs, SOP-compliant analytics tagging, dark-navy pinned Talk to Sales bar. Session covered: C-suite Talk to Sales requirement, cart term-param gap closure, FAB redesign, viewport overflow fix, sales bar visibility iterations (light grey → warmer grey → dark navy pivot), MBG placement debate ending in removal from picker, top-section pixel compaction (~100px recovered). Files: bluehost-plan-picker-v6.html (canonical), preview wrapper, plugin source at /Users/dhiraj.makam/Documents/Claude/plugins/bluehost-plugin/.

## Image/asset notes

Recommended carousel or before/after:

1. **Before/after of the sales bar** — light-grey "invisible" version vs the dark-navy "popped" version. This is the strongest single visual; demonstrates the tone-inversion lesson at a glance. Screenshot both at the same viewport for direct comparison.

2. **The redundancy screenshot** — the head section with "Find your fit" + "Made just for you" + progress label "YOUR MATCH" + eyebrow "YOUR MATCH" all visible. Annotate or circle the three instances of the same idea. Optional but pairs well with redundancy paragraph.

3. **The cart URL pair** — code snippet of `/api/v1.0/cart/packages/wpStarter` vs `/api/v1.0/cart/packages/wpStarter?term=3y`. Optional; the prose alone reads fine, but a code visual adds credibility for the dev-leaning audience.

If picking one: go with the sales bar before/after. Highest signal-to-noise, and the most visceral "oh I see what he means" moment.

## Variants considered

**Variant A — The tone-vs-hue arc (1310 chars).** Single-story focus: only the sales bar visibility journey. Tighter, sharper "aha." Lost: the breadth of three different failure modes; the human-required thesis is implied not stated.

**Variant B — The redundancy hunt (1380 chars).** Single-story focus: only the pixel-budget redundancy find. Practical/tactical tone. Lost: the same breadth issue, and the lesson feels more like a tip than an insight.

Chosen variant (combined, 2270 chars) ties three concrete failures together to support the explicit thesis: AI alone fails on high-stakes surfaces. Each example shows a different *kind* of mistake (factual error, framing trap, missed pattern recognition) — together they make the human-required argument harder to dismiss as one-off.

## Hook check

Opening: "Built a plan picker widget for Bluehost last week. AI wrote 90% of the code. I caught 100% of the mistakes that would have shipped."

- Survives the ~210 char mobile see-more cutoff ✓
- Specific (named product, named percentages, named role) ✓
- Counterintuitive framing ("90/100" inverts the "AI replaces humans" narrative) ✓
- Invites the read-on ("which mistakes?") ✓
