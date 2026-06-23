# Reference 02 — The framing playbook

## The Research-vs-Product test (run on every draft)
Ask of the pitch's core claim:
- Could a competent engineer build this in a quarter with known methods? -> It's engineering. Reframe.
- Is there something that could genuinely **fail** — undecidable, unmeasured, uncalibrated, unproven? -> That's the research. Lead with it.

If you cannot name what could fail, you do not yet have a research pitch.

## The measurement-science reframe (the highest-value move)
Most software pitches describe *doing* something (detecting, generating, automating). Convert "doing" into one of:
- **Bounding error** — not "we detect X" but "we measure and bound how much X we miss."
- **Calibrating confidence** — not "we flag findings" but "each finding carries a probability that matches observed accuracy."
- **Verifying correctness** — not "we transform Y" but "we mechanically prove the transformation preserved behavior."
The original tool becomes *feasibility evidence*; the measurement/verification is the research.

## The prerequisite move
Find the sentence that makes your research target a *prerequisite* for everything downstream. Template: "Because [downstream correctness] cannot exceed [your target's correctness], [a single failure of your target] defeats [the whole goal]." This converts "why does this metric matter?" into an argument the reviewer must engage.

## The 8-point self-rubric (score each 0-5; aim high on all)
1. **Technical gap clarity** — can a reviewer state the unsolved problem in one sentence?
2. **Innovation distinctness** — is this more than implementation/integration/consulting?
3. **Research uncertainty** — could the work fail in a meaningful way?
4. **Phase I discipline** — proving feasibility, not building the whole company?
5. **Measurement plan** — explicit, falsifiable success/failure metrics?
6. **Commercial pull** — a buyer with urgent, ideally mandated, pain?
7. **Competitive defensibility** — does it explain why incumbents don't already solve it?
8. **Team credibility** — evidence the applicant can execute?

Weakest categories are usually 1, 3, 7 (framing) and 8 (solo teams). Fix framing in the text; fix team off-page with a named advisor.

## Using working code correctly
Working systems, tests, demos, and validation runs are *de-risking evidence*: they let you say "the engineering substrate is in hand, so Phase I funds the science, not the plumbing." Never let the working system become the *point* of the pitch.
