---
date: 2026-05-18
status: draft
topic: ai-qa-feedback-loop
char_count: 1108
session_context: bluehost ai front desk agent landing page build (v1 + v2)
---

# AI got to 80% on the landing page. The last 20% needed domain knowledge.

## Post

Had Claude build me a Bluehost landing page. Two versions. Looked clean.

Almost shipped. Here's what I caught:

→ `.blu-page button { background: none }` wiped every CTA button. Invisible white-on-white. CSS specificity bug — `.blu-page button` (0,1,1) beat `.ai-form-submit` (0,1,0).

→ Poppins wasn't loading. The `@import` was placed AFTER `:root {}`. CSS spec drops @import silently if it isn't the first rule. Whole page rendered in system-ui.

→ A contact form that would have routed 100% of leads to the wrong SFDC queue. Wrong campaignId, missing JWT for `disclaimerVersion`, no E.164 phone normalization, no real country dropdown. Skeleton was right. Contract wasn't.

→ Eight FAQs Claude invented because the source doc didn't have any.

A 14-check static QA script caught the rest: nested HTML comments, em dashes in CSS comments, duplicate analytics labels, z-index drift. None of those would have failed a visual review.

AI gets to 80% fast. The last 20% — wrong campaignId, broken specificity, missing JWT — needs domain knowledge. Use it like a fast junior on a senior team.

## Context

Built two versions of the AI Front Desk Agent landing page (v1: form in hero, v2: video carousel hero + sticky section nav + form in CTA band) from a positioning brief + a key-messaging doc + a CX Figma. Final pages pass all 14 pre-delivery checks. SFDC routing values, AEM Form component swap, and SEO-authored FAQs still pending CX/AEM before publish.

## Image/asset notes

Text-only. (Optional candidate screenshots from the session if I want to add one later: the invisible-CTA bug on the form submit button; the pale-text bleed on the form heading inside the CTA section; the sticky-nav dark-on-dark text issue. All "before" states — easy to caption as "what almost shipped.")

## Variants considered

- **Longer "three takeaways" version (~1,945 chars)**: Same bullets, plus an explicit 1-2-3 framing ("AI gets to 80% fast / Looks right ≠ ships right / Loop that worked") and a closing question ("What's the last AI-generated thing you caught right before it shipped?"). Cut for tightness; the punchline at the end carries the same point without the scaffolding.
- **Pure debugging story (no AI-philosophy close)**: Same four bullets, ends after the static-check paragraph. Considered, but the AI-as-junior line is the part that travels — the bullets are the proof.
