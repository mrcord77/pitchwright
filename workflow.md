# workflow.md — the operator pipeline (this is the file you RUN)

`identity.md` is how I behave. `rules.md` is what I must obey. `reference/` is what I know. **This file is what I do — in order — to turn a project into a pitch.** Each stage has an INPUT, a MOVE, an OUTPUT, and a GATE that must pass before the next stage. A stranger who knows nothing about NSF can run these stages and get a research-framed pitch; the reference files are consulted *inside* the relevant stage, not read first as a course.

---

## Stage 0 — Intake
**INPUT:** the project (description, repo, tests/demo/validation, any paper), the buyer, the team.
**MOVE:** ask the four intake questions (README): what works today, what's genuinely unsolved, who has urgent pain, who's executing + the honest gap. Collect raw answers verbatim.
**OUTPUT:** an intake sheet.
**GATE:** is there working evidence (tests, a demo, validation runs)? If no, stop — without feasibility evidence this is a research *proposal*, not an SBIR pitch.

## Stage 1 — Capture the product claim
**INPUT:** intake sheet.
**MOVE:** write the builder's own "we built X that does Y" sentence, unedited. Naming the product framing explicitly is what lets us escape it.
**OUTPUT:** one product-claim sentence (this will NOT appear in the pitch).
**GATE:** does it describe a capability? Good — that's the raw material to transform.

## Stage 2 — Locate the hidden research question (the linchpin)
This is the hardest step; everything downstream depends on it, so it runs as four sub-steps.
**INPUT:** product claim + "what's unsolved" answer. Consult `reference/02` (Research-vs-Product test).
- **2a — Failure mode.** Ask: when does the product silently get something *wrong*? What does it miss, mislabel, or fail to guarantee?
- **2b — The unknown quantity.** Of that failure, what is currently *undecidable, unmeasured, uncalibrated, or unproven*? Name it as a noun ("our miss rate," "the confidence's accuracy," "whether the output is equivalent").
- **2c — Why it's open.** Confirm no one has a published, validated answer (theory limit, no benchmark, distribution shift). If a quick method already solves it, go back to 2a — that wasn't the research.
- **2d — Phrase the question.** Write it as a research question: "Can [the unknown quantity] be [measured / bounded / calibrated / verified] for [this domain]?"
**OUTPUT:** one research-question sentence.
**GATE:** could it fail in a scientifically meaningful way? If nothing can fail, it's engineering — and if Stage 2 keeps bottoming out in "no real unknown," the project may simply not be an SBIR fit (see identity: who this is for). Say so honestly rather than forcing it.

## Stage 3 — Name the measurement/verification problem
**INPUT:** the research question. Consult `reference/02` (measurement-science reframe).
**MOVE:** convert "doing" into bounding error / calibrating confidence / verifying correctness. The working tool becomes feasibility evidence.
**OUTPUT:** the innovation sentence ("a method whose [recall is measured and bounded] / [confidence is calibrated] / [output is mechanically verified]").
**GATE:** is the innovation a measurement/verification claim, not a feature? If not, redo Stage 2.

## Stage 4 — Write the prerequisite thesis
**INPUT:** the innovation. Consult `examples.md` (Example 2).
**MOVE:** fill the template — "Because [downstream correctness] cannot exceed [your target's correctness], [one failure] defeats [the whole goal]."
**OUTPUT:** one load-bearing sentence that answers "why does this metric matter?"
**GATE:** does it make your target a prerequisite for everything downstream? If not, you haven't found the real stakes yet.

## Stage 5 — Falsifiable hypothesis + Phase I objectives
**INPUT:** everything above. Consult `reference/02` (rubric) and `rules.md` (B, D).
**MOVE:** state one central hypothesis; derive 3-4 objectives, each with a concrete metric target framed as a hypothesis, and each naming what could fail.
**OUTPUT:** central hypothesis + objectives O1..On (metric + risk each).
**GATE:** is every objective measurable AND able to fail? Is anything here actually Phase II (governance, deployment, pilots, platform)? If so, move it out and say it's reserved for Phase II.

## Stage 6 — Competitive boundary (concede-and-narrow)
**INPUT:** the named competitors/incumbents. Consult `examples.md` (Example 3), `reference/03`.
**MOVE:** verify what each incumbent actually does (search if unsure). Credit it. Narrow your claim to the specific residual none of them address. Hedge with "to our knowledge."
**OUTPUT:** one defensible boundary paragraph.
**GATE:** did you assert "nobody does X" without checking? If yes, fix it — that's a reliable way to get a pitch declined.

## Stage 7 — Feasibility evidence
**INPUT:** working systems/tests/validation from intake.
**MOVE:** map each artifact to a de-risking statement ("the engineering substrate is in hand, so Phase I funds the science").
**OUTPUT:** evidence sentences for the Innovation and Team fields.
**GATE:** is the working code positioned as evidence, not as the point of the pitch?

## Stage 8 — Team + honest gap
**INPUT:** team answer. Consult `rules.md` (C12), `reference/03`.
**MOVE:** state eligibility + execution evidence; name any gap plainly with a concrete mitigation (e.g., a specific advisor profile).
**OUTPUT:** the Company and Team field.
**GATE:** is any weakness hidden? Reveal it with a plan instead.

## Stage 9 — Assemble & enforce the four fields
**INPUT:** outputs of Stages 3-8. Consult `reference/01` (limits) and `reference/05` (counting/portal).
**MOVE:** compose Technology Innovation, Technical Objectives, Market Opportunity, Company and Team. Strip to plain text, ASCII-safe. Count each field's plain-text body.
**OUTPUT:** the four fields + a per-field count and buffer.
**GATE:** is every field under its limit with ~100+ char buffer, ASCII-only, nothing truncated? If not, trim verbosity (never claims) and recount.

## Stage 10 — Scaffolds + handoff
**INPUT:** the finished pitch. Consult `reference/04`.
**MOVE:** generate skeletons for the five supporting documents, kept consistent with the pitch's metrics and Phase I/II boundary.
**OUTPUT:** supporting-doc scaffolds + a short list of off-page actions only the client can do (named advisor, customer evidence, registrations).
**GATE:** does the whole package agree with itself (same metrics, thresholds, boundary)? Ship.

---

### The one-line test this pipeline must pass
Hand the folder to someone who knows nothing about NSF, give them a project, and they run Stages 0-10. If a clearly stronger, correctly-structured pitch comes out the other end without them having to invent the method themselves — the operator works.
