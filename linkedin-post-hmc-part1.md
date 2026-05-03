# LinkedIn Post Draft — Help Me Choose: Part 1

**Status:** DRAFT — for Dhiraj to review and post manually  
**Date:** May 2, 2026  
**Series:** Part 1 of 2

---

## We built a product recommendation quiz for VPS hosting. Here's what the data taught us.

When someone lands on a VPS hosting page, they see 4 plans with different specs. NVMe 2, NVMe 4, NVMe 8, NVMe 16. Each with different vCPU counts, RAM, storage, pricing tiers.

For a developer who knows exactly what they need, this is fine. But most visitors aren't sure. They're evaluating. They leave.

We looked at five major VPS providers — DigitalOcean, Hetzner, Vultr, Hostinger, Linode. Not one of them helps buyers choose before checkout. No guided buying, no use-case mapping, no recommendation engine. The configurator comes after you've already committed to a plan.

That's where the friction lives. So we built a "Help Me Choose" modal — a 4-question quiz embedded in the pricing page hero:

1. What are you building? (AI agents, website, dev environment, exploring)
2. What software do you want pre-installed? (OpenClaw, n8n, WordPress, LAMP, cPanel, or plain OS)
3. How heavy is your workload?
4. What's your budget?

Based on the answers, a weighted scoring engine recommends two plans side-by-side with full specs, pricing, and a one-click CTA that deep-links to the configurator with the right plan + software pre-selected.

No guessing. No comparing spec tables. Answer four questions, get a recommendation, click through.

**How I built it — working with AI as a build partner.**

I didn't hand this off to AI and wait for output. I fed it everything: the full product spec sheet, all four pricing tiers across three billing terms, renewal rates, cPanel licensing tiers, the ten pre-install applications with their minimum system requirements, every configurator URL parameter, and the Adobe Analytics tagging pattern we use in production.

The depth of what you feed AI determines the quality of what comes back.

From there, the process was iterative — competitor audit, pricing page UX teardown (found 7 issues), wireframing the quiz flow, building the scoring engine, prototyping the result cards, and then the most precise part: analytics tagging.

Adobe Analytics Activity Map tracks every click as `{type}/{location}:{label}`. The modal uses a 2-attribute pattern with no `data-element-type`. Every label had to be unique within its location scope. Getting this wrong doesn't throw errors — it silently breaks your dashboard segmentation, and you don't notice until someone asks why the numbers don't add up.

We verified every tag against the live production DOM before shipping.

**Then we looked at the data.**

After a few weeks in production, Adobe Analytics told us something we didn't expect:

- Less than 2% of page visitors clicked "Help Me Choose"
- But those who did converted at over 3x the page average
- They also selected slightly higher-value plans

The quiz was doing exactly what it was supposed to — reducing decision paralysis and guiding users to the right plan with confidence.

**The modal was working. The problem was nobody could find the button.**

It was a ghost button — transparent background, thin white outline, sitting on a blue hero. Next to a solid green "Compare Plans" button that gets all the visual attention. On mobile, a chat popup ("Need help deciding?") literally covered the Help Me Choose button.

Over 98% of visitors never saw the quiz that converts 3x better.

**The takeaway:**

Build → measure → learn sounds obvious, but the "learn" part often surprises you. We assumed we'd need to improve the quiz itself. The data said the quiz was fine — the CTA needed to be visible.

Sometimes the best feature on your page is the one nobody can find.

What's the most impactful feature on your site that users can't find?

---

*Part 2 coming soon: How we rebuilt the modal with dynamic question flows, real brand logos, and CTA visibility fixes designed to multiply adoption.*

---

**Suggested hashtags:** #CRO #UX #WebDevelopment #AdobeAnalytics #ProductDesign #ConversionOptimization
