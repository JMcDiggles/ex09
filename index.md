---
layout: default
---

# COMP110 Data Analysis Project: Building Coding Intuition

**By Jackson Hartke and Garek Dixon**

## Overview

For our COMP110 Data Project, we explored the question: **does prior programming experience meaningfully affect how students experience this course?** Specifically, we wanted to test the idea that students who come into COMP110 with little or no prior programming experience find the course more difficult, understand less of the material, and visit office hours more frequently than their more experienced peers. If true, that would provide evidence that the course should add a regular, low-stakes code-writing workshop dedicated to building problem-solving intuition for newer programmers.

## The Idea

The course should add a weekly low-stakes code-writing workshop focused on building problem-solving intuition because it will help students who struggle with the coding aspect of the course develop stronger foundations in writing code from scratch — creating value especially for students enrolled who arrive without prior programming experience.

## The Data

We used the anonymized COMP110 student survey, which collected responses from 764 students in the course on a wide range of topics including their prior experience, perceptions of difficulty, and use of course resources.

The columns most relevant to our analysis were:

- **`prior_exp`** — Self-reported prior programming experience (None, 2-6 months, 7-12 months, 1-2 years, Over 2 years)
- **`difficulty`** — How difficult the student finds COMP110 (Likert scale, 1 = Very Easy, 7 = Very Difficult)
- **`understanding`** — How much the student feels they understand (Likert scale, 1 = Lost, 7 = Understand Everything)
- **`oh_visits`** — Average number of office hours visits per assignment (0–5+)
- **`programming_effective`** — How effective students find programming assignments at helping them learn (Likert scale, 1–7)

## Analysis

### Distribution of Prior Programming Experience

We started by looking at how prior experience is distributed across our class — to see what mix of students COMP110 is actually serving.

<img src="/ex09/static/imgs/chart1_count.png" alt="Bar chart of student count by prior programming experience" width="700"/>

The chart confirms what our `count` results showed: the overwhelming majority of students enter COMP110 with little to no prior programming experience — 478 of 764 (~62%) report less than a month of prior coding. This matters because any intervention targeted at this group would benefit the largest possible share of the class.

### Difficulty by Prior Experience

Next, we looked at how students with different levels of prior experience rated the course's difficulty using a box plot.

<img src="/ex09/static/imgs/chart2_difficulty.png" alt="Box plot of difficulty rating by prior experience" width="700"/>

The trend is clear and monotonic: the median difficulty rating drops as prior experience increases. Students with no prior experience report a median difficulty of 5/7 (between Difficult and Very Difficult), while students with over 2 years of experience report a median of 2/7 (Easy) — a 3-point gap on a 7-point scale.

### Understanding by Prior Experience

We then looked at the inverse: how much students felt they understood the material.

<img src="/ex09/static/imgs/chart3_understanding.png" alt="Bar plot of understanding rating by prior experience" width="700"/>

Understanding scores follow the opposite trend, as expected: students with no prior experience average 4.0/7, while students with over 2 years average 5.9/7. The pattern increases steadily across every experience tier.

### Office Hours Use by Prior Experience

Finally, we examined whether students with less prior experience rely on office hours more often.

<img src="/ex09/static/imgs/chart4_oh_visits.png" alt="Violin plot of office hours visits by prior experience" width="700"/>

Students with no prior experience average **1.17 office hours visits per assignment** — roughly **2.5 times more** than students with over 2 years of experience (0.47 visits). The shape of the violins also shows that newer students have a much wider distribution that extends to 4+ visits per assignment, while experienced students tightly cluster near zero.

## Conclusion

The data clearly supports the idea that COMP110 should add a regular, low-stakes code-writing workshop focused on building problem-solving intuition for students with little to no prior programming experience. Across every metric we examined — difficulty, understanding, and office hours use — students entering with no prior experience reported a meaningfully different course experience than students with significant prior experience. Given that this group represents ~62% of the class, an intervention targeted at building coding intuition for newer programmers would benefit the largest possible share of students.

**Potential costs and trade-offs.** Adding a weekly workshop is not free — it requires TA time, planning, and material development, all of which are constrained resources during a semester. Mandatory attendance could feel patronizing to students with prior experience and force them into a session that does not benefit them; an opt-in approach would mitigate this. Workshops are also only effective if students actually attend, and students already overwhelmed with COMP110 plus other coursework may not have the bandwidth to add another weekly commitment.

**Extensions and future work.** Several refinements would strengthen this idea. Future surveys should ask students directly whether they would attend an optional code-writing workshop. A small pilot study could test the workshop with a subset of students for one semester and compare quiz/final performance against a control group. The analysis could also be extended by combining `prior_exp` with `ap_principles`, `ap_a`, and `prior_time` into a more holistic "preparedness score" — that might reveal even sharper distinctions. Finally, while our data shows newer students struggle more, it does not directly prove a workshop would close that gap; a properly designed experiment would be needed to confirm causation rather than correlation.

---

*This project was completed for COMP110 (Spring 2026) at UNC Chapel Hill.*