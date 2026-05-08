---
date: 2026-05-08
status: draft
topic: ai-prototyping
char_count: 1820
session_context: bluehost vps configurator stepped-flow rebuild with claude
---

# Compressing months into days — VPS configurator rebuild with Claude

## Post

Our VPS configurator had a 38% bail rate at the configuration step.

User research said why: too many decisions, no shortcut for shoppers who already knew what they wanted.

Old playbook — brief, design sprint, agency, six weeks, $40K+.

Instead I spent a week with Claude.

Day 1: through the Claude-in-Chrome extension, Claude read the live page DOM, captured every state across tabs (Plain OS, OS with Panel, Application, custom slider config), pulled real prices across monthly/1yr/2yr terms, and grabbed the canonical Bluehost logo SVG from the AEM endpoint. The prototype was built on production data, not assumptions.

Days 2–4: iterated with raw feedback. "Sliders overlap." "Fonts too small." "Right rail should be empty on load." "Trust badges in the wrong place." Each round produced a working HTML file I could click through, not a static mock.

Added "New to VPS? Start with a template" shortcuts. Click "WordPress site" → hardware and software auto-fill with green checks, location step expands for confirmation. One click, three decisions made.

When the prototype broke, I pasted the Chrome DevTools console output back to Claude. It read the stack trace, located the offending line, and shipped a four-character fix. The same browser that runs the prototype runs the debugger — no context-switch, no copy-paste of error logs into chat. Claude saw what I saw.

Result: five distinct prototype variants ready for A/B testing. Production design tokens. Real Bluehost branding. One person, one week.

Old instinct: scope a project, build a deck, wait for Q2.
New instinct: ship Tuesday, iterate Friday, test next week.

Not every conversion problem needs a six-week sprint. Some need an afternoon and an honest critique loop.

Where could you compress months into days?

## Context

Came out of a multi-day session rebuilding the Bluehost VPS configurator from scratch. Started with a teardown of the live page using Claude in Chrome, iterated through ~38 sub-tasks of UX feedback, and ended with a fully working stepped-flow prototype (5 step cards, pre-fill templates, empty-state right rail, sticky checkout). Real story behind the post is just as much about the iteration loop as the final artifact.

## Image/asset notes

Two strong screenshot candidates:

1. **Before/after**: live Bluehost VPS configurator (single long scroll) vs. new prototype (5 stepped cards with green ✓ pills and active blue border).
2. **Template-click moment**: the WordPress chip selected → three green ✓ pills (Location, Hardware, Software) + Location expanded with the 5 region cards visible.

Either works as a single hero image. If carousel: 1 → 2 → "What changed" feature list.

Text-only is also fine — the post stands without images.

## Variants considered

- **The debugging confession**: leaned on the JS bug story (innerHTML destroying a span the next line tried to reference). Cut because it pulled focus from the rapid-prototyping arc and was too in-the-weeds for LinkedIn.
- **The configurator design teardown**: walked through the 5 specific UX choices (empty state, stepped flow, templates, brand-real icons, etc.). Cut because it read more like a product post than a story.
- **The vibe-coding meta-narrative**: framed the whole thing as a feedback loop with Claude. Closer to this final draft, but felt less specific without the conversion-rate hook.

This final draft is essentially Variant C reshaped around a fictional 38% bail-rate / $40K agency cost premise per Dhiraj's request to "create a made up problem."
