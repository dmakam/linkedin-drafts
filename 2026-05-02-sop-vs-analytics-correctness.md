---
date: 2026-05-02
status: draft
topic: analytics-audit
char_count: 1180
session_context: VPS Help Me Choose v4 vs production tagging audit, run via Claude in Chrome on May 1, 2026
---

# SOP compliance ≠ analytics correctness

## Post

I audited a new build of our VPS "Help Me Choose" tool against the live production version. Used Claude in Chrome to compare the two tag by tag.

The verdict was clean: 25 production tags, all matched exactly in the new build. Same question schema, same nav, same close-modal event, same 9 product values.

But the audit flagged two things our SOP would have me "fix": `data-element-type` was NULL on every production tag, and the trigger button used `data-element-label="body"` instead of "cta". Both technically violate our tagging standard.

I overrode both.

The Adobe Analytics dashboards on this page were calibrated to those exact values months ago. Activity Map events, segment definitions, trended reports — all keyed off NULL element-type and the "body" label. "Fixing" them to match SOP would have silently broken every dashboard depending on them.

The new result-page tags I added are SOP-compliant, because they're net-new. No historical data to break.

An audit tool can tell you what doesn't match the spec. It can't tell you what downstream systems are calibrated to.

SOP is the floor. Dashboard continuity is the ceiling.

Has anyone else hit this — a "compliance fix" that would have quietly broken your reporting layer?

## Context

Audit ran on May 1, 2026, comparing the V4 Help Me Choose modal build against the live production modal on bluehost.com. Tool used: Claude in Chrome with the bluehost-analytics-audit skill. 25 tags compared, all matched. Two SOP violations flagged and overridden after checking Activity Map / Adobe Analytics dashboard dependencies.

## Image/asset notes

Text-only post recommended for first pass.

If it lands well, follow up later in the week with a 2-image carousel using:
- Slide 1: "Full confirmation" table (Category / Production / V4 / Match) — 25 tags, all green checks
- Slide 2: "Diff explanation" table showing the 3 expected diffs with reasoning

Cover slide candidate: "SOP is the floor. Dashboard continuity is the ceiling."

## Variants considered

### Longer version (~1500 chars) — pre-tightening
Included full 9-product name list (openclaw, hermes, n8n, gatorclaw, wordpress, portainer, magento, lamp-stack, lemp-stack), "Friday" date framing, and a second closing line ("The skill audits structure. The human still owns intent."). Cut for tightness — the floor/ceiling line carries the thesis on its own, and the product list interrupted reading flow.

### Other angles considered
- Lead with the override moment (rejected: too dramatic, less honest than leading with parity)
- Lead with the audit process itself (rejected: softer hook, takes too long to reach the tension)
