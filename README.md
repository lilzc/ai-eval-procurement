# Buying AI You Cannot Verify: Evidence Standards for Public-Sector AI Procurement

**Policy memorandum ｜ Zhicheng (Ryan) Liu ｜ M.P.P. Candidate, University of Chicago Harris School of Public Policy**
liupostno@gmail.com ｜ github.com/lilzc ｜ August 2026

---

## Executive summary

Public agencies increasingly buy AI systems on vendor-reported accuracy figures. Those figures are
generally *true* and routinely *uninformative*, because nothing in a typical procurement requires the
vendor to disclose the three things that determine whether a number means anything: what was fixed
before the evaluation ran, what the system was compared against, and how confident the estimate is.

This memo proposes four disclosure requirements that agencies can attach to an AI solicitation without
hiring evaluation specialists, without prescribing a technology, and without the ability to inspect the
model. Each is stated as a document the vendor must file, so compliance is checkable by a contracting
officer rather than a data scientist.

The recommendations are drawn from building evaluation infrastructure for a probabilistic forecasting
model and publishing the result — which was that the model **lost to a trivial baseline at every
configuration tested**, a conclusion the same evaluation would have concealed had it been designed
slightly differently. Full technical record: **[github.com/lilzc/kronos-eval](https://github.com/lilzc/kronos-eval)**.

---

## 1. The problem is not vendor dishonesty

The failure mode this memo addresses does not require anyone to lie.

An evaluation reports a single number chosen from many that could have been reported, compared against
nothing in particular, with no statement of uncertainty. Every step can be performed in good faith and
the result can still be unreproducible and unactionable. Three specific mechanisms recur:

**Metric selection after seeing results.** When the evaluation criterion is fixed after the numbers are
in, the reported figure is the best of an unstated number of attempts. Nothing distinguishes this from
the case where it was the only attempt, and the difference is the entire evidentiary value.

**Absolute thresholds with no control.** A requirement such as "retrieval accuracy ≥ 75%" sounds like a
quality bar. It is not, unless someone has established what a trivial method scores on the same task. Suppose,
for illustration, that keyword search reaches 74% and the system reaches 76%: the agency has bought two
points at the price of a machine-learning deployment, and the solicitation gave it no way to find out.
The criterion itself is not hypothetical — I encountered this exact acceptance threshold, stated with no
control, on a commercial engagement, and specified the controlled comparison that would make the
increment measurable. (That comparison was specified, not yet executed; the engagement was at
pre-build stage.)

**Confident and wrong.** Accuracy says nothing about whether a system knows when it is uncertain. In the
forecasting system I evaluated, prediction intervals labeled "80% confidence" contained the true outcome
**22.8%** of the time. A user acting on those intervals would have been misled in a specific,
quantifiable, and completely invisible way — invisible, because the headline accuracy metric was
unaffected. For any AI deployed as decision support to a human, this is the property that governs harm,
and it is almost never in a solicitation.

> **The generalizable finding.** In the same body of work, a shorter configuration cut the model's loss
> gap by roughly 90% and raised its win rate from 24.6% to 40.4%. The tempting conclusion — "tuning
> substantially improves performance" — is wrong. The mechanism was that the shorter configuration
> caused the model to behave more like the trivial baseline. **The improvement was convergence toward
> the null, not skill.** An evaluation that reported only the improvement, with no baseline and no
> mechanism, would have been accurate and completely misleading.

---

## 2. Why the standard remedies underperform

**"Require an accuracy threshold."** Sets a bar in a unit whose meaning depends on the task's base rate.
Meeting it is evidence of nothing without a control.

**"Require third-party audit."** Sound, but supply-constrained and expensive, and it arrives after the
architecture is fixed. It should be reserved for high-consequence deployments, not treated as the
general instrument.

**"Require explainability."** Addresses a different problem. A well-explained system that is
systematically overconfident remains dangerous, and the explanation may itself be post-hoc.

**"Require model access."** Most agencies cannot act on it, and vendors resist it as trade secret. The
requirements below deliberately assume **no access to the model** — they constrain the *evidence*, not
the technology.

---

## 3. Recommendations

Each is a filing, not a performance standard. A contracting officer can verify that the document exists,
is dated, and says what it must — without evaluating its technical merit.

### R1 — Pre-registration filed before evaluation begins

Require the vendor to file, **with a verifiable timestamp before any evaluation data is touched**: the
primary metric, the decision threshold, the test population, and the disposition rule. Any subsequent
change is filed as a numbered amendment stating what changed and why.

*Why this works:* it does not require the agency to judge whether the metric is good — only to observe
that it was chosen before the answer was known. It converts an unfalsifiable claim into a dated record.

*Cost:* one document. In my own use this was a version-controlled configuration file that the tooling
refused to overwrite.

### R2 — Mandatory naive baseline

Require every reported performance figure to be accompanied by the same figure for at least one **trivial
method** on the same data — keyword matching, the most common outcome, the status quo process, or random
selection, as applicable.

*Why this works:* it makes the *incremental* value of the purchase the reported quantity. Agencies buy
the difference; they should be quoted the difference.

*Cost:* usually hours. The baseline is by construction the cheapest thing to build.

### R3 — Calibration reported alongside accuracy, in bins

Where the system expresses confidence, require reported confidence against observed frequency **broken
into bins**, not pooled. Aggregate calibration can look adequate while the high-confidence band — the
one users act on — is badly miscalibrated.

*Why this works:* it directly measures whether a human should trust the system's own certainty, which
determines whether a human-in-the-loop safeguard functions or is theater.

*Cost:* a table. It requires no new data collection.

### R4 — A stated scope of non-coverage

Require the vendor to state, in the deliverable itself, **what a passing result does not establish**:
populations not represented, conditions not tested, failure modes not measured.

*Why this works:* it shifts the burden of identifying limits from the agency (which lacks the
information) to the vendor (which has it), and creates a record for the post-incident question of
whether a failure was disclosed as out of scope.

*Cost:* a paragraph.

---

## 4. Implementation notes

**Proportionality.** R1–R4 are cheap enough to apply to any AI solicitation. Independent verification —
re-running the evaluation on agency-held data — should be reserved for high-consequence uses, defined by
irreversibility and by the affected population's ability to contest an adverse outcome.

**Enforceability without expertise.** Each requirement is checkable as a document. This is deliberate:
a standard that only a data scientist can enforce will not be enforced.

**The failure mode of this proposal.** These requirements produce paperwork that is filed and unread. The
mitigation is to make R2 (baseline) and R3 (binned calibration) **numeric fields in the award record**,
so that a comparison across awards is mechanical rather than requiring anyone to read four PDFs.

**What this does not address.** Disparate impact across protected groups, data provenance and consent,
model updates after award, and vendor lock-in are real and out of scope here. R1–R4 are a floor on
*whether the system works as claimed*, not a complete AI procurement framework.

---

## 5. Disclosure

I built and published the evaluation described above as a personal research project, including the
finding that the model I evaluated **failed**, and two post-publication corrections to my own write-up
after I found errors in it. The technical record and both corrections are public at
**[github.com/lilzc/kronos-eval](https://github.com/lilzc/kronos-eval)**; a companion evaluation is fully
reproducible from source at **[github.com/lilzc/wc2026-eval](https://github.com/lilzc/wc2026-eval)**,
including a documented case where the published accuracy figure **went down** after I fixed a flaw in my
own code.

That last case is the argument of this memo in miniature. The corrected number is lower and more
truthful, and nothing in a conventional procurement would have caused it to surface.
