# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Delivery driver
- **Goal , what this user is ultimately trying to achieve:** Complete each stop and keep moving through the route without losing time to the app or calling dispatch.
- **Friction / moment of misery , the specific pain blocking their goal:** Marking a stop delivered takes three taps across three screens, so the driver gives up on the app flow.
- **Current workaround , the external tool or manual process they rely on (M2):** The driver texts the dispatcher to report the completed stop instead of recording it in RouteLogic.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** RouteLogic risks losing customers and market position to leaner competitors because complexity slows frontline teams’ time-critical fleet coordination.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** RouteLogic Velocity makes time-critical fleet coordination faster and simpler for frontline teams, while keeping enterprise capabilities available when needed.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** Not directly. The RouteLogic funnel tracks coordinators, not drivers. Completion falls from 71% at route assignment to 48% at compliance checks. Compliance takes 14.6 minutes vs. a 3-minute benchmark. That shows a separate frontline bottleneck; it doesn’t explain why drivers skip delivery confirmation.
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** Not applicable to RouteLogic. This question is about StreamLine. The RouteLogic snapshots do not show month-one driver retention or onboarding drop-off.
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** Not applicable to RouteLogic. My persona is a delivery driver, not a Wanderer. The snapshots do not link driver stop-confirmation behavior to customer lifetime value.
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** It supports simplifying the default view, but doesn’t prove causation. Drivers use the Live Dispatch Board (88%) far more than AI Predictive ETAs (11%). Coordinator scheduling adoption (42%) is a separate workflow and doesn’t explain the driver’s texting workaround.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Only at the broader level. The coordinator funnel shows work going unfinished in RouteLogic, but doesn’t show whether coordinators switch tools. M2 gives the specific driver behavior: the driver skips the three-screen confirmation and texts dispatch.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Drivers × Core Dispatch (4.3/5) is the closest cell, but it doesn’t score stop confirmation separately. Coordinator NPS fell 30 points, from +18 to −12, and 4 of 5 accounts cited complexity as a churn reason, versus 1 of 8 two years earlier. That makes the retention risk urgent without attributing churn to this one workaround.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Marking a stop delivered takes three taps across three screens, so the driver gives up and texts the dispatcher instead.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** The closest driver metric is Core Dispatch CSAT: 4.3/5, but it does not confirm friction at stop level. The broader urgency signal is that average daily time lost to manual workarounds rose from about 9 to 31 minutes. The pilot needs to establish the driver’s stop-confirmation baseline.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** A delivery driver who wants to complete each stop and keep moving without losing time in the app or contacting dispatch; the three-screen confirmation flow gets in the way.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Remove the three-screen delivery confirmation flow so drivers can record a completed stop in RouteLogic without texting dispatch.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** More drivers record deliveries directly in RouteLogic, giving dispatch a more current fleet view and reducing manual follow-up. That gives fleets a reason to keep running daily operations in RouteLogic, supporting retention.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Driver-recorded confirmation rate: the percentage of independently verified delivered stops that drivers mark delivered in RouteLogic before starting the next stop. Proposed target: +15 percentage points versus the existing flow.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Required proof-of-delivery completeness: the percentage of delivered stops requiring proof that have valid proof attached. This rate must not decline versus the existing flow.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Run a four-week controlled pilot. Scale if confirmation improves by at least 15 percentage points, proof completeness holds, and the sample is large enough to judge both. If volume is too low, extend the pilot before deciding. If the lift falls short, revise the flow; if proof completeness drops, pause rollout.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** If RouteLogic Velocity lets delivery drivers confirm a completed stop by voice while stopped, replacing three taps across three screens, then the driver-recorded confirmation rate will rise by at least 15 percentage points versus the existing flow over four weeks, without reducing required proof-of-delivery completeness. More deliveries recorded directly in RouteLogic should reduce reliance on texts and help keep RouteLogic the tool fleets run on.
[hypothesis-and-metrics (3).md](https://github.com/user-attachments/files/35677262/hypothesis-and-metrics.3.md)
# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star_ |Delivery-to-dispatch visibility time: Median time from verified delivery to the stop showing as delivered in RouteLogic. |  30% shorter than the existing flow. | Dispatch gets a current fleet view without chasing texts. |
| _Leading indicator_ | Driver-recorded confirmation rate: Percentage of verified deliveries that drivers mark delivered in RouteLogic before starting the next stop.|  +15 percentage points versus the existing flow.| Shows whether drivers are replacing the texting workaround. |
| _Guardrail_ |Proof-of-delivery completeness: Percentage of delivered stops requiring proof that have valid proof on record.  | No decline versus the existing flow. | Ensures faster confirmation doesn’t weaken an enterprise requirement. |
