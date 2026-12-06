---
layout: single
title: "HEART-GeN Summer Scholars"
description: "Paid, 10-week summer research in computational biology and genomics at Northwestern University in Chicago. Applications for the 2027 cohort are open through January 29, 2027."
permalink: /summer-scholars/
toc: true
author_profile: true
---

The **HEART-GeN Summer Scholar Program** is a structured summer research
experience in computational biology, genomics, scientific communication, and
professional development.

The program is a **paid, full-time, 10-week** research experience hosted by the
[HEART-GeN Lab](https://krotosbenjamin.github.io/) on Northwestern's medical
campus in Chicago.

This is a defined enrichment program, not a general assistantship. Scholars
complete a structured curriculum, work together on a shared research question,
and leave with a written report, a final presentation, a draft conference
abstract, and a mentorship network.

**Applications for the 2027 cohort are open through Friday, January 29, 2027,
at 11:59 p.m. Central.** The program runs June 1–August 6, 2027.
{: .notice--success}

[Apply for the 2027 cohort](https://forms.gle/Ezgwzdjh8j1SVxyVA){: .btn .btn--primary}

## 2027 Research Theme

### Decoding the Genetics of Brain and Cardiovascular Health Using AI

**Research Question:** How does genetic variation influence the abundance and
diversity of RNA across different cell types, and how can artificial
intelligence help us understand these regulatory mechanisms?

Scholars will use computational biology, genomics, and artificial intelligence
to investigate how genetic differences influence cellular function, with
applications in neuroscience and cardiovascular biology. Working
collaboratively, scholars will explore biological datasets, evaluate AI
predictions, and investigate the reliability of computational approaches for
understanding gene regulation in human health and disease.

## Scholar Tracks

### Underclassmen Scholar

**Open to:** Incoming first-year students and rising sophomores at any
accredited college or university\
**Stipend:** $4,000 (fixed, for the 10-week program)

**Eligibility**
- Incoming first-year student with fall enrollment confirmed or rising sophomore
- Not currently eligible for or enrolled in any Northwestern-sponsored
  undergraduate summer research program
- No prior research or coding experience required

**What you'll do:** A mentor will guide you through reproducing a figure and
explaining what it shows.

### Upperclassmen Scholar

**Open to:** Rising juniors and rising seniors\
**Stipend:** $7,000 (fixed, for the 10-week program)

**Eligibility**
- Rising junior or rising senior at any accredited college or university
- At least one academic year of prior research experience in any field
- Not eligible for the Northwestern Summer Research Opportunities Program
  (SROP)

**What you'll do:** Design a comparison, test when a prediction holds up, and
document what you find.

## Program Snapshot

- **Dates:** June 1–August 6, 2027
- **Duration:** 10 weeks, full-time (normally 40 hours/week)
- **Location:** Northwestern University Feinberg School of Medicine, Chicago, IL
- **Format:** In-person
- **Stipend:** $4,000 for Underclassmen Scholars and $7,000 for Upperclassmen
  Scholars (fixed, for the 10-week program)
- **Housing:** Summer housing in Chicago is provided. We will share housing
  details before you decide whether to accept an offer.

## What Scholars Do

All HEART-GeN Summer Scholars engage in hands-on computational research,
scientific communication, mentorship, and a structured professional development
curriculum.

### Research Training

- Learn R and Python programming for biological data analysis
- Learn computational biology, genetics, and genomics, with applications in
  neuroscience and cardiovascular biology
- Analyze genomic data, test predictions against data, and explain what the
  evidence supports
- Evaluate predictions from AI models and the reliability of computational
  approaches
- Work in Linux/Unix environments and use high-performance computing (HPC)
  resources
- Use Git and GitHub for version control and collaborative research
- Keep a reproducible research notebook and develop reproducible research
  workflows

### Scientific Communication

- Attend the HEART-GeN Summer Writing Workshop
- Lead a journal club discussion on a paper relevant to their project
- Write a report summarizing their summer research
- Deliver a final oral presentation to the lab and invited guests
- Write a draft abstract for conference submission

### Mentorship

- Meet weekly one-on-one with Dr. Benjamin
- Receive near-peer mentorship from senior undergraduates, graduate students,
  and lab research staff

### Professional Development

Scholars participate in sessions on:

- Building Resilience in STEM
- Clean Coding
- Improv for Science Communication
- School After Undergrad
- Resume/CV development
- Responsible Conduct of Research (RCR)
- Social Media in STEM

### Program Outcomes

By the end of the program, scholars will have contributed to an active research
project, prepared a written report, delivered a research presentation, drafted
a conference abstract, and developed a network of mentors and peers.

## Application Information

**Applications open:** December 7, 2026\
**Application deadline:** Friday, January 29, 2027, at 11:59 p.m. Central\
**Applications:** [Apply for the 2027 cohort](https://forms.gle/Ezgwzdjh8j1SVxyVA)

### Key Dates

| Date | Milestone |
| --- | --- |
| December 7, 2026 | Applications open |
| January 29, 2027, 11:59 p.m. Central | Applications close |
| By February 12, 2027 | Interview invitations sent |
| February 2027 | Finalists interview online |
| By February 26, 2027 | First-round offers sent |
| June 1–August 6, 2027 | Summer Scholars program |

### Application Materials

**All tracks**
- Statement on why you want to join HEART-GeN and what you want to learn (250
  words max)
- One-page resume; you may include coursework, employment, projects, service,
  caregiving, and other experience you want us to consider
- Availability to participate full time, in person in Chicago, June 1–August 6,
  2027

**Underclassmen Scholar only**
- Unofficial transcript or coursework list
- Describe a difficult problem you worked through, what you tried, and what you
  learned; it can come from any part of your life, including work, school, home,
  or your community

**Upperclassmen Scholar only**
- Brief description of prior research (2-3 sentences): where you worked, what
  you contributed, and what you learned

We especially encourage applications from students who have had limited access
to research and from groups historically underrepresented in genomics,
neuroscience, and computational biology.

Questions? Email
[allister.suarez@northwestern.edu](mailto:allister.suarez@northwestern.edu?subject=HEART-GeN%20Summer%20Scholar%20Application)
with subject line: **HEART-GeN Summer Scholar Application**

## Cohort Archive

{% for cohort in site.data.summer_scholars.cohorts %}
### {{ cohort.year }} Cohort

**{{ cohort.title }}**\
**Program start:** {{ cohort.start_date }}

{% if cohort.research_theme %}
**Research theme:** {{ cohort.research_theme }}

{{ cohort.research_summary }}
{% endif %}

{% if cohort.announcement_url %}
[Read the cohort announcement]({{ cohort.announcement_url | relative_url }})
{% endif %}

#### Upperclassmen Scholars

{% assign upperclassmen = cohort.scholars | where: "track", "Upperclassmen Scholar" %}
<ul>
{% for scholar in upperclassmen %}
  <li><strong>{{ scholar.name }}</strong>, {{ scholar.institution }}; {{ scholar.standing }}; {{ scholar.program }}</li>
{% endfor %}
</ul>

#### Underclassmen Scholars

{% assign underclassmen = cohort.scholars | where: "track", "Underclassmen Scholar" %}
<ul>
{% for scholar in underclassmen %}
  <li><strong>{{ scholar.name }}</strong>, {{ scholar.institution }}; {{ scholar.standing }}; {{ scholar.program }}</li>
{% endfor %}
</ul>

#### Affiliate Scholars

{% assign affiliates = cohort.scholars | where: "track", "Affiliate Scholar" %}
<ul>
{% for scholar in affiliates %}
  <li><strong>{{ scholar.name }}</strong>, {{ scholar.institution }}; {{ scholar.standing }}; {{ scholar.program }}</li>
{% endfor %}
</ul>

#### Roster

| Scholar | Track | Institution | Standing | Program/Major |
| --- | --- | --- | --- | --- |
{% for scholar in cohort.scholars -%}
| {{ scholar.name }} | {{ scholar.track }} | {{ scholar.institution }} | {{ scholar.standing }} | {{ scholar.program }} |
{% endfor %}

{% endfor %}
