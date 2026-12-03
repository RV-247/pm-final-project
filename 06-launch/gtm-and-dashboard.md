# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | Step Progress Indicator for driver stop confirmation. Shows Review → Proof → Confirm on mobile so drivers know where they are and what’s left, without adding taps |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, This is a change to an existing workflow. Awareness alone doesn’t help; success means drivers finish stop confirmations in RouteLogic before moving to the next stop.
- **Target audience:** Last-mile drivers using the mobile stop-confirmation flow at the three pilot accounts. Dispatchers and fleet leads are the secondary audience: they reinforce the workflow and flag recurring text workarounds.

## Launch Tier
- **M, Targeted**, Reach is limited to three existing accounts. There’s no direct revenue target; the business upside is stronger adoption and retention. A silent release risks drivers overlooking the change and continuing to text dispatch.

## Channels
1. **Owned: In-app pilot announcement	Reaches drivers where they already work. Show it outside the active confirmation flow so it adds no taps.**
2. **Owned: CS email to pilot account leads	Gives fleet leads the rollout dates, eligible driver groups, and a clear way to report issues.**
3. **Earned: Dispatcher-led shift huddle	A trusted local dispatcher can show drivers what changed before routes start and reinforce when texting is still appropriate for exceptions.**

## Enablement & Assets
Reuse the mobile prototype for a 30-second walkthrough. Create a one-page driver guide, a shift-huddle script, and a short FAQ for CS and Support covering missing proof and stops that still show Open. Give Sales a brief explaining the pilot scope and what not to promise: fewer screens, voice confirmation, or a GA date.

## Ownership, Budget & Timeline
- **Ownership & budget:** PM: launch decision and weekly dashboard. Assign one named engineer to rollout and one to measurement, the designer to the walkthrough and guide, and the CS lead to account briefings and feedback. Replace role placeholders with confirmed names before kickoff. Use existing channels and demo assets. The main costs are team time for instrumentation, mobile QA, and onboarding. No paid media or produced video. Confirm before kickoff that both groups can be measured consistently against independently verified deliveries.
- **Timeline:** Beta, before kickoff: Check mobile usability, event tracking, and proof rules. Launch moment, week 1: Enable B5 for the pilot group, keep a comparable group on the existing flow, and brief account leads. Post-launch, weeks 2–4: Review metrics and feedback weekly. At the end of week 4, decide whether to expand, iterate, or pause; extend only if the data is insufficient.

## Success Metrics
- **Metrics:** Primary: Driver-recorded confirmation rate	At least +15 percentage points versus the existing flow in the share of independently verified deliveries drivers confirm in RouteLogic before the next stop.

Secondary: Delivery-to-dispatch visibility time	30% shorter median time from verified delivery to Delivered appearing in RouteLogic. Track stops that never update separately so they don’t make the median look better.

Guardrail: Required proof-of-delivery completeness	No decline versus the existing flow in the share of stops requiring proof that have valid proof on record.
- **Bad signal to watch for:** Drivers start the flow but still abandon it at Proof or Confirm, and dispatch still reports routine completion texts. That points to friction in the workflow, not lack of awareness.
- **Likely post-launch decision:** If drivers understand the indicator but confirmation misses the target, fix the step where they abandon rather than adding more launch messaging. Double down only if the confirmation target is met, proof completeness holds, and the sample is sufficient. Pause expansion if proof completeness falls.
