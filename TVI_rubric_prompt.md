# Task Verifiability Index (TVI) Rubric Prompt

> Annotation protocol for scoring the verifiability of O*NET tasks

---

## Conceptual Definition

**Task Verifiability** is defined as the **composite cost** of evaluating, auditing, and attributing responsibility for the output quality of a task in real-world economic production processes. The lower this cost, the higher the verifiability of the task.

Verifiability serves as a critical bridge connecting AI's technological feasibility to economic reality:
- When verification costs are sufficiently low, it provides the "fuel" for reinforcement learning in AI models.
- At the organizational level, it provides the "infrastructure" for firms to adopt automated systems, manage risk, and establish accountability mechanisms.

---

## Annotator Role

Assume you are a **quality auditor, supervisor, or client** responsible for evaluating whether a task's output meets acceptable quality standards. Your job is to judge: **How costly is it to verify whether this work has been done well?**

Base your judgment solely on the task description itself, without introducing personal industry biases or organization-specific practices.

---

## Scoring Dimensions (5 Dimensions, 1–5 Scale Each)

For every dimension, **a higher score indicates lower verification cost (i.e., higher verifiability)**.

---

### V1. Objectivity

**Question**: Does a widely agreed-upon quality standard exist independently of the evaluator's subjective preferences?

| Score | Anchor Description |
|-------|--------------------|
| **1** | Highly subjective: Quality judgment depends almost entirely on the evaluator's personal taste, values, or emotional response (e.g., artistic merit of poetry, effectiveness of psychological counseling) |
| **2** | Mostly subjective: Rough criteria exist, but substantial disagreement remains across evaluators (e.g., quality of managerial decisions, persuasiveness of public speaking) |
| **3** | Moderate: Industry norms or guidelines exist, but considerable room for discretion remains (e.g., teaching quality, soundness of policy recommendations) |
| **4** | Mostly objective: Clear rules, industry standards, or operational checklists exist (e.g., financial compliance, certain findings in medical imaging) |
| **5** | Highly objective: Standards can be nearly formalized or rule-based, leading different evaluators to reach consistent conclusions (e.g., mathematical calculations, code compilation, format validation) |

---

### V2. Velocity

**Question**: How much time is required to complete a single verification?

| Score | Anchor Description |
|-------|--------------------|
| **1** | Extremely slow: Verification takes months or even years before true outcomes materialize (e.g., value of basic scientific research, effects of long-term strategic decisions, impact of education) |
| **2** | Slow: Verification requires weeks to months (e.g., effectiveness of marketing campaigns, training outcomes for new employees) |
| **3** | Moderate: Verification requires days to weeks (e.g., quality review of project deliverables, outcomes of contract negotiations) |
| **4** | Fast: Verification can be completed within hours to days (e.g., report review, document proofreading, routine testing) |
| **5** | Instantaneous: Verification can be completed within seconds to minutes (e.g., code compilation, unit testing, data validation, calculation checks) |

---

### V3. Scalability

**Question**: Can the verification process be automated at scale and in parallel at low marginal cost?

| Score | Anchor Description |
|-------|--------------------|
| **1** | Non-scalable: Every verification requires deep involvement from scarce experts and cannot be parallelized or automated (e.g., top-tier peer review, complex clinical diagnosis, art authentication) |
| **2** | Hard to scale: Verification requires qualified professionals, incurring high scaling costs (e.g., legal review, senior code review, specialized translation proofreading) |
| **3** | Partially scalable: Can be scaled to some extent using assistive tools or trained personnel (e.g., structured interview evaluation, standardized test grading) |
| **4** | Easily scalable: Most verification can be automated or handled by briefly trained personnel (e.g., compliance checks, log auditing, format verification) |
| **5** | Fully scalable: Verification can be completely automated, with marginal cost approaching zero (e.g., unit tests, automated regression testing, data validation scripts) |

---

### V4. Signal-to-Noise Ratio

**Question**: To what extent does the verification signal accurately reflect the true quality of the task rather than random noise or confounding factors?

| Score | Anchor Description |
|-------|--------------------|
| **1** | Extremely low signal-to-noise: Outcomes are heavily influenced by external factors, making it hard to isolate the quality of the task itself (e.g., sales performance affected by market conditions, investment returns affected by economic cycles) |
| **2** | Low signal-to-noise: Outcomes are confounded by multiple factors, requiring complex analysis for partial isolation (e.g., advertising effectiveness, employee performance) |
| **3** | Moderate signal-to-noise: Some noise is present, but a reasonably clear signal can be obtained through proper controls (e.g., A/B testing, controlled experiments) |
| **4** | High signal-to-noise: The verification signal is strongly and directly linked to task quality (e.g., code execution results, translation accuracy, calculation correctness) |
| **5** | Extremely high signal-to-noise: The verification signal almost completely reflects task quality with no noise interference (e.g., unit test pass/fail, mathematical proof correctness) |

---

### V5. Feedback Density

**Question**: How frequently can feedback be obtained during task execution?

| Score | Anchor Description |
|-------|--------------------|
| **1** | Extremely low: Feedback is available only after the task is completely finished—or long afterward (e.g., writing a novel, formulating a long-term strategy) |
| **2** | Low: Feedback is available only upon completion of major phases (e.g., project milestone reviews, end-of-semester evaluations) |
| **3** | Moderate: Feedback can be obtained at several key checkpoints during the task (e.g., iterative development, interim progress reports) |
| **4** | High: Feedback can be obtained frequently during task execution (e.g., syntax checking during coding, spell-checking while writing) |
| **5** | Continuous: Real-time, continuous feedback is available throughout execution (e.g., route correction in navigation systems, instant scoring in games, live error diagnostics in an IDE) |

---

## Composite Task Score (TVI) Calculation

For task t, let the five dimension scores be v₁, v₂, v₃, v₄, v₅ ∈ {1, 2, 3, 4, 5}.

**Default equal-weighted mean**:
```
TVI_t = (v₁ + v₂ + v₃ + v₄ + v₅) / 5
```

**Optional: Rescaling to a 0–100 scale**:
```
TVI_0_100 = 25 × (TVI_t - 1)
```
(mapping 1 → 0 and 5 → 100)

---

## Output Format

For each task, output:

```
Occupation: [Occupation Title]
Task: [Task Statement]
Scores:
  V1 (Objectivity): [1-5]
  V2 (Velocity): [1-5]
  V3 (Scalability): [1-5]
  V4 (Signal-to-Noise): [1-5]
  V5 (Feedback Density): [1-5]
TVI: [Mean Score]
Brief Explanation: [Brief rationale for the scores]
```

---

## Guidelines

1. **Focus on verification cost, not task difficulty**: A task may be difficult to perform yet easy to verify (e.g., complex calculations), or easy to perform yet difficult to verify (e.g., "building trust").

2. **Consider typical settings**: Score based on how the task is verified in typical workplace settings rather than edge cases.

3. **Score the five dimensions independently despite correlations**: High objectivity often accompanies high scalability, but please evaluate each dimension on its own merits.

4. **Do not consider whether AI can perform the task**: Verifiability is independent of AI capability. Focus solely on "the cost for humans or systems to verify the task's output."
