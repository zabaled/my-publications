
# Alexey Zabegin — Research Publications
[![Website](https://img.shields.io/badge/Research-Website-0969DA?style=for-the-badge&logo=github)](https://zabaled.github.io/my-publications/)
[![DOI](https://img.shields.io/badge/DOI-10.66308%2Fair.e69362342-blue?style=for-the-badge)](https://doi.org/10.66308/air.e69362342)
[![Publications](https://img.shields.io/badge/Publications-2-2E8B57?style=for-the-badge)](#published-research)
[![Year](https://img.shields.io/badge/Year-2026-555555?style=for-the-badge)](#published-research)

## About

This repository hosts the academic research portfolio of **Alexey Zabegin**, Senior AI Engineer at HautAI, Tallinn, Estonia.

The portfolio presents published research in artificial intelligence, distributed systems, software engineering, cache consistency, and failure diagnosis.

**Research website:**  
https://zabaled.github.io/my-publications/

---

## Published Research

### 1. Distributed Cache Invalidation Method with a Bounded Data Staleness Guarantee

**Author:** Alexey Zabegin  
**Journal:** European Journal of Technical and Natural Sciences  
**Year:** 2026  
**Issue:** No. 6  
**Pages:** 12–19  
**ISSN:** 2414-2352  
**DOI:** [10.29013/EJTNS-26-6-12-19](https://doi.org/10.29013/EJTNS-26-6-12-19)

#### Research Overview

This research addresses data consistency in distributed cache systems used in high-load applications.

The proposed method combines monotonic object versioning, event-driven cache invalidation, and time-bounded cache reads.

The study establishes conditions under which a specified data staleness bound can be maintained, including scenarios involving message delays and losses.

An architectural implementation using Redis and Apache Kafka is described.

#### Key Contributions

- A distributed cache invalidation method combining versioning, events, and time-bounded reads.
- Mathematical conditions for maintaining bounded data staleness.
- Analysis of concurrent operations and delayed or lost invalidation events.
- An architectural implementation approach using Redis and Apache Kafka.
- Analytical comparison of cache invalidation mechanisms and their limitations.

#### Research Keywords

Distributed Caching · Cache Invalidation · Data Consistency · Bounded Staleness · Object Versioning · Redis · Apache Kafka · High-Load Systems

#### Publication Links

- [Read the Official Publication](https://ppublishing.org/archive/publication/2453-distributed-cache-invalidation-method-with-a-)
- [DOI](https://doi.org/10.29013/EJTNS-26-6-12-19)
- [Journal Website](https://ppublishing.org/edition/the-european-journal-of-technical-and-natural-scie)

#### Citation

Zabegin, A. (2026). Distributed cache invalidation method with a bounded data staleness guarantee. *European Journal of Technical and Natural Sciences*, (6), 12–19. https://doi.org/10.29013/EJTNS-26-6-12-19

---

### 2. Localizing Failures in AI Agent Pipelines with Structured Execution Traces

**Author:** Alexey Zabegin  
**Journal:** American Impact Review  
**Publication Type:** Original Research  
**Published:** April 30, 2026  
**DOI:** [10.66308/air.e69362342](https://doi.org/10.66308/air.e69362342)

#### Research Overview

This study investigates failure localization in AI agent pipelines using structured execution traces.

Failures in large language model applications may become visible several steps after the originating error, making root-cause identification challenging.

The research evaluates whether preserving structured execution-trace field identities improves failure localization compared with flattened textual representations.

#### Research Dataset

The evaluation includes:

- **219** failed agent executions
- **5,936** candidate execution steps
- **173** task groups
- **3** AI agent systems
- **5** task-grouped evaluation folds

#### Key Findings

- Separate-field encoding achieved 24.7% exact Top-1 localization accuracy.
- Flat representation achieved 23.3% exact Top-1 accuracy.
- Top-3 coverage increased from 46.6% to 50.7%.
- A combined ranking approach placed the annotated failure step within the selected quarter of records in 67.6% of traces.
- Field separation alone did not demonstrate a clear improvement in exact failure localization.

The results support the use of structured execution traces for lightweight diagnostic triage.

#### Research Keywords

AI Agents · Large Language Models · Failure Localization · Structured Execution Traces · Software Engineering · Observability · Diagnostic Triage

#### Publication Links

- [Read the Official Publication](https://americanimpactreview.com/article/e69362342)
- [DOI](https://doi.org/10.66308/air.e69362342)
- [Article and PDF](https://americanimpactreview.com/article/e69362342)

#### Citation

Zabegin, A. (2026). Localizing failures in AI agent pipelines with structured execution traces. *American Impact Review*. https://doi.org/10.66308/air.e69362342

---

## Research Areas

### Distributed Systems

- Distributed Cache Architectures
- Cache Invalidation
- Data Consistency
- Bounded Data Staleness
- High-Load Software Systems
- Redis and Apache Kafka

### Artificial Intelligence

- Artificial Intelligence
- Large Language Models
- AI Agent Systems
- Failure Localization
- Structured Execution Traces
- AI Observability
- Automated Diagnostic Triage

### Software Engineering

- Distributed Architecture
- Reliability Engineering
- Performance and Scalability
- Reproducible Evaluation

---

## References and Citations

### Publication 1

Zabegin A. Distributed cache invalidation method with a bounded data staleness guarantee // European Journal of Technical and Natural Sciences. 2026. No. 6. P. 12–19.

DOI: https://doi.org/10.29013/EJTNS-26-6-12-19

### Publication 2

Zabegin, A. (2026). Localizing failures in AI agent pipelines with structured execution traces. American Impact Review.

DOI: https://doi.org/10.66308/air.e69362342

---

## Research Website

The academic publication portfolio is hosted using GitHub Pages.

**Website:**  
https://zabaled.github.io/my-publications/

**GitHub Repository:**  
https://github.com/zabaled/my-publications

### Technologies

- HTML5
- CSS3
- GitHub Pages
- Responsive Web Design

---

## Author

**Alexey Zabegin**  
Senior AI Engineer / Senior Software Engineer / Team Lead

**GitHub:** [@zabaled](https://github.com/zabaled)

---

## Publication Information

All research publications listed in this repository link to their respective official journal records.

For authoritative bibliographic information, article full texts, and publication metadata, please refer to the publishers' websites.

© 2026 Alexey Zabegin
