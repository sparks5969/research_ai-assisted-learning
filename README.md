# AI Assistance, Performance, and Learning: Evidence from a Field Experiment

**Authors:** Sining Wang, Scott Shane, Yufan Dong, Heyu Xiong, Jie Ning, Leonardo Madureira, Richard Boyatzis

*Weatherhead School of Management, Case Western Reserve University*

*Draft: March 2026*

---

## Overview

This repository contains data and materials for a randomized field experiment studying how different **modes** of generative AI assistance affect student learning outcomes, performance, time allocation, and perceptions of learning in undergraduate courses.

The central finding is that **how AI is used matters more than whether it is used**. While two AI modes substantially improve students' immediate task performance during practice, none of the AI modes produce detectable gains in assessed learning (quiz performance).

---

## Abstract

This paper reports causal evidence from a randomized field experiment embedded in introductory accounting and economics courses that tests how different modes of generative AI assistance affect learning and perceptions of learning. Students were randomized at the student–topic level within session blocks to one of four conditions: no AI, AI that solves problems for them, AI that clarifies mistakes, and interactive AI learning.

We find no statistically detectable increase in quiz performance across AI modes. Two AI modes—solution provision and interactive assistance—significantly increase practice performance. Solution-providing AI additionally reduces student perceptions of learning, whereas interactive AI does not meaningfully change perceptions. AI that clarifies mistakes produces no detectable effects on any outcome. Overall, the findings are consistent with changes in the timing and structure of cognitive work rather than changes in student effort.

**Keywords:** Generative AI, AI-assisted learning, field experiment, randomized controlled trial, higher education

**JEL Codes:** I21, I23, C93, C90, J24

---

## Experimental Design

### Setting

The experiment was conducted in two undergraduate courses at Case Western Reserve University:
- Introductory Accounting (ACCT 100)
- Introductory Microeconomics (ECON 101)

**Sample:** 411 unique student participants across 6 instructors and 4 sections per course, yielding **1,821 student–topic level observations**.

### Treatment Conditions

Students were randomized at the **student–topic level** within session blocks (within the same topic, class section, instructor, and timing) to one of four conditions:

| Condition | Label | Description |
|-----------|-------|-------------|
| T0 | No AI | Control — independent practice with no AI support |
| T1 | AI Solves the Problem | AI generates final answers directly without explanation |
| T2 | AI Clarifies Mistakes | Students complete problems independently first, then may consult AI to clarify specific errors |
| T3 | Interactive AI Learning | AI tutor provides step-by-step guidance and prompts without supplying final answers |

### Session Structure

Each experimental session followed a standardized format within regular class time:
1. **Lecture** (~40 min) delivered by the course instructor
2. **Practice stage** — 10 topic-specific problems, with AI access varying by treatment assignment
3. **Quiz stage** — 10 independent problems on the same topic, no AI available in any condition
4. **Post-activity survey** — 10-item Likert scale measuring perceived learning and satisfaction

### Outcome Measures

- **Practice performance** — score on the 10-question practice (0–10 scale)
- **Quiz performance** — score on the 10-question quiz (0–10 scale); primary measure of learning
- **Quiz–practice difference** — quiz score minus practice score (captures divergence between supported and independent performance)
- **Perceived learning** — composite index from 10-item post-activity survey (5-point Likert scale)
- **Time on task** — system-generated timestamps for practice and quiz stages (seconds)
- **Quiz fluency** — points earned per minute on the quiz (efficiency of knowledge application)

---

## Key Findings

### Main Results

| Outcome | T1: AI Solves | T2: AI Clarifies | T3: Interactive AI |
|---------|:---:|:---:|:---:|
| Practice performance | **+1.33 pts** (p<0.01) | No effect | **+0.58 pts** (p<0.01) |
| Quiz performance | No effect | No effect | No effect |
| Student perceptions | **Negative** (p<0.01) | No effect | No effect |
| Quiz–practice difference | **−1.37 pts** (p<0.01) | No effect | **−0.64 pts** (p<0.01) |

### Time Allocation and Mechanisms

**T1 (AI Solves):** Reduces practice time (~21–24 sec less) and increases quiz time (~19–20 sec more), with no change in total time-on-task and no improvement in quiz fluency. This pattern is consistent with **cognitive substitution** — AI replaces independent reasoning during practice, deferring cognitive work to the quiz stage.

**T3 (Interactive AI):** Increases practice time (~117–121 sec more), reduces quiz time (~23–24 sec less), increases total time-on-task, and improves quiz fluency by ~0.12–0.13 points per minute. This pattern reflects **cognitive scaffolding** — deeper engagement during practice lowers cognitive friction at assessment, even though average quiz scores are unchanged.

**T2 (AI Clarifies):** No detectable effects on any outcome. Preserving the requirement for independent problem solving leaves both performance and learning unchanged.

### Interpretation

The divergence between practice and quiz performance for T1 and T3 shows that higher AI-assisted task completion does not equal learning. The results are driven by changes in *how* and *when* cognitive work occurs, not by changes in overall effort. The key risk of AI in education is not reduced effort per se, but the **outsourcing or restructuring of key cognitive processes** during the learning activity.

---

## Repository Contents

```
.
├── AI-Assisted Learning_03172026.pdf   # Working paper (March 2026 draft)
└── share_data/
    └── all_canvas_wide_dec11.csv       # Canvas LMS data from participating courses
```

---

## Implications

**For instructors and institutions:**
- Avoid equating higher observed performance during AI-assisted activities with learning gains.
- AI tools that preserve students' responsibility for generating solutions (e.g., T2) are less likely to distort learning, even if they do not yield immediate performance gains.
- Governance frameworks should address the **structure** of AI use, not just access.

**For researchers:**
- Evaluations of AI in education should jointly examine performance under support and performance under independent conditions.
- Time allocation and efficiency (fluency) measures reveal cognitive mechanisms that performance levels alone cannot detect.

---

## Citation

Wang, S., Shane, S., Dong, Y., Xiong, H., Ning, J., Madureira, L., & Boyatzis, R. (2026). *AI Assistance, Performance, and Learning: Evidence from a Field Experiment*. Working paper, Weatherhead School of Management, Case Western Reserve University.

---

## Acknowledgments

This research was financially supported by Cloudforce LLC. The authors thank the participating instructors for opening their classrooms to the study, and Jonathan Ernest, Jenny Hawkins, Abraham Joseph, and Piotr Skomra for their cooperation and support.
