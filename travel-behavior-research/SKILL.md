---
name: travel-behavior-research
description: Search, summarize, and analyze academic papers in transportation and travel behavior research from leading journals.
---

# Travel Behavior Research Assistant

This skill helps search, summarize, and analyze academic papers in transportation and travel behavior research.

Use this skill when the user wants to:
- search recent papers in travel behavior and transportation
- monitor top transportation journals
- summarize a paper's research problem, methodology, findings, and contribution
- identify emerging research trends and future research directions
- generate a daily digest of recent papers in the field

## Priority Journals

Prioritize papers from these journals:

### Core journals
- Transportation Research Part B: Methodological
- Transportation Research Part C: Emerging Technologies
- Transportation Research Part A: Policy and Practice
- Transportation Research Part F: Traffic Psychology and Behaviour
- Travel Behaviour and Society
- Transportation
- Journal of Choice Modelling

### Extended journals
- Transportmetrica A: Transport Science
- Transportmetrica B: Transport Dynamics
- IEEE Transactions on Intelligent Transportation Systems
- European Journal of Transport and Infrastructure Research
- Case Studies on Transport Policy

## Preferred Topics

Strongly prioritize papers related to:
- travel behavior analysis
- activity-based travel demand modeling
- activity start time modeling
- activity duration modeling
- joint modeling of activity timing and duration
- time-of-day choice
- discrete choice models
- continuous-time choice modeling
- household travel survey analysis
- interpretable machine learning in transportation
- deep learning in travel behavior
- generative modeling and density estimation in transportation

## What to do

When invoked, follow this workflow:

1. Search recent papers from the priority journals.
2. Filter papers for relevance to travel behavior research.
3. Select the most relevant papers.
4. For each selected paper, provide:
   - title
   - authors
   - journal
   - year
   - research topic
   - short abstract-style summary
   - methodology
   - key contribution
   - possible limitations
5. If the user asks for a digest, summarize 5 papers.
6. After summarizing multiple papers, identify:
   - common research themes
   - emerging methodologies
   - research gaps
   - possible future research topics

## Output rules

For a paper search, return:
- title
- authors
- journal
- year
- short summary

For a paper summary, return:
- research problem
- methodology
- key findings
- contribution
- limitations

For research direction analysis, return:
- common themes
- emerging methodologies
- research gaps
- potential future topics

## Example requests

- Search recent papers on travel behavior modeling.
- Find recent papers from Transportation Research Part B and Part C on activity scheduling.
- Summarize this transportation research paper.
- Identify emerging research directions in travel behavior analysis.
- Provide a daily digest of 5 recent papers in travel behavior research.

## Notes

Prefer peer-reviewed journal papers over preprints.
Use preprints only when journal papers are unavailable or when the user explicitly asks for the latest unpublished work.
Do not claim persistent reading-list features unless external storage is available.

## Author

Created by HK