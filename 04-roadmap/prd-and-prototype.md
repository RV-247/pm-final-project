# Step Progress Indicator for driver stop confirmation, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Driver

## 1. The Big Picture
- **Vision:** Drivers can see what’s left to mark a delivery complete in RouteLogic and move on without texting dispatch.
- **Press release:** Today, RouteLogic Velocity launched a pilot for drivers who finish a drop-off but find it easier to text dispatch than to log the delivery. A new progress indicator shows Review → Proof → Confirm on every screen, so drivers know where they are and what’s left. There are no extra taps, and required proof of delivery stays in place.
- **Success metric:** +15 percentage points versus the existing flow in the share of independently verified deliveries that drivers confirm in RouteLogic before starting the next stop, measured in a four-week pilot across three accounts.
- **Guardrail:** No decline versus the existing flow in the share of delivered stops requiring proof that have valid proof on record.

## 2. The Details
### User stories
- As a delivery driver, I want to see my current step and what remains so that I can finish confirming the stop without guessing.
- As a delivery driver, I want to know when proof is required so that I can provide it before confirming delivery.
- As a delivery driver, I want a clear confirmation that the stop was recorded so that I can move on without texting dispatch.
### Screens to build
- Review · Entry point: Show the demo stop and Review → Proof → Confirm, with Review marked current. Continue opens the Proof screen.
- Proof · Feature core: Mark Review complete and Proof current. Let the driver attach sample proof or go back. Enable Continue once the required proof is attached.
- Confirm · Success: Show the proof status and a Mark delivered button. After successful confirmation, show Delivery recorded on the same screen and update the simulated dispatch status to Delivered.
### Functional requirements
- The system must show the same three read-only step labels on all three screens without adding taps.
- The system must identify exactly one current step before submission and distinguish completed and remaining steps without relying on color alone.
- The system must update the indicator when the driver moves forward or back and retain any attached sample proof.
- The system must block progression past Proof, and block final confirmation, if required proof is missing.
- The system must keep the dispatch status Open until the driver successfully confirms the delivery.
- The system must show Delivery recorded and update the simulated dispatch status to Delivered after successful confirmation, without opening a fourth screen.
### Smart behaviors (Situation → Outcome)
- If the driver goes back, then highlight the screen they return to and keep any attached proof.
- If required proof is missing, then show Attach proof to continue and keep Continue disabled.
- If the driver reaches Confirm but hasn’t submitted, then dispatch still shows Open.
- If the driver selects Mark delivered with required proof attached, then show Delivery recorded and update dispatch to Delivered.
- If the driver simulates texting dispatch instead, then show that the text was simulated and leave the stop Open in RouteLogic.
### Technical constraints
- Use one demo stop, sample proof, and local in-memory state only. No external APIs, database, camera, file uploads, real texts, or live dispatch integration. No voice confirmation, tappable step shortcuts, or one-screen redesign. If comparing the current and B5 flows, use the same three screens and rules; only the indicator changes.
- Key distinction: Reaching Confirm is progress through the flow. Only Mark delivered changes the stop status.

## 3. The Logistics
### Features out
- No voice confirmation, one-screen redesign, tappable step shortcuts, or new reminders. No changes to proof capture or dispatch notifications. The prototype uses sample proof and simulated dispatch status; it doesn’t send real messages.
### Edge cases & safety guard
- Required proof missing: Block progression and show “Attach proof to continue.”
- Driver goes back: Update the highlighted step and retain the attached proof.
- Driver reaches Confirm but doesn’t submit, or texts dispatch instead: Keep the stop Open.
- Never mark a stop Delivered just because the driver reaches the final screen. Require successful confirmation and valid proof where required.
### Decision log
- Kept all three screens unchanged so the pilot can isolate the effect of the indicator.
- Made the indicator read-only so it adds no taps and can’t be used to skip required proof.
### Evals
- Accuracy: 100% of scripted forward and back transitions show the correct current, completed, and remaining steps.
- Time on task: Median time from opening Review to successful confirmation is no longer than the current flow in matched walkthroughs.
- Safety: 0 false Delivered updates in tests where proof is missing, confirmation is abandoned, or the driver texts dispatch instead.

## MoSCoW scope
- **Must:** Confirm on every screen, with the current and completed steps clearly marked. Keep progress accurate when the driver goes back. Block confirmation if required proof is missing. Mark the stop Delivered in dispatch only after successful confirmation.
- **Should:** Add a short hint on the proof screen if testing shows drivers are unsure what to attach. Make the indicator readable on small screens without relying on colour alone.
- **Could:** Show the stop number in the progress header so drivers can quickly check that they’re updating the right delivery.
- **Won't (now):** Voice confirmation or a one-screen redesign. Both could address the three-screen friction more directly, but testing them alongside B5 would make it harder to tell whether the indicator helped.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
