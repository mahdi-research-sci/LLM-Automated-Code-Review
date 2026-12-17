# Empirical Evaluation of Large Language Models in Automated Code Review and Software Defect Detection

<p align="center">
  <strong>AI for Software Engineering (AI4SE)</strong>
  <br>
  Research Project | Advanced Software Engineering
</p>

---

## Overview

Code review is a fundamental software engineering practice for improving code quality, identifying software defects, and maintaining software reliability.

With the rapid advancement of Large Language Models (LLMs), automated code review has gained significant research attention. However, generating review comments that resemble human feedback is not necessarily equivalent to identifying actual software defects.

This project investigates the capabilities and limitations of LLMs in automated code review, with a particular focus on defect detection, repository-level context understanding, false positive reduction, and practical evaluation in real-world software development workflows.

The central motivation is to move beyond simple code-to-text generation toward more reliable, context-aware, and defect-focused automated code review.

## Research Objectives

The main objectives of this research are:

- Investigating the effectiveness of LLMs in automated code review.
- Evaluating their ability to identify meaningful software defects.
- Exploring repository-level context extraction techniques.
- Studying multi-role LLM architectures for improving defect detection.
- Investigating approaches to reduce false positives and irrelevant review comments.
- Examining evaluation methods that better reflect real-world code review scenarios.
- Understanding the challenges of integrating AI-based review systems into software development workflows.

## Research Challenges

This research focuses on several important challenges in LLM-based automated code review.

| Challenge | Description |
|---|---|
| Context Understanding | Extracting relevant code context beyond the modified code snippet. |
| Defect Detection | Identifying actual software defects rather than generating plausible review comments. |
| False Positive Reduction | Filtering irrelevant, incorrect, or unnecessary review comments. |
| Evaluation Reliability | Moving beyond text similarity metrics toward defect-oriented evaluation. |
| Workflow Integration | Producing actionable feedback aligned with developers' workflows and code locations. |

## Research Background

Traditional automated code review approaches have often formulated the task as code-to-text generation, where a model receives a code snippet and generates a review comment.

However, practical code review requires more than generating text. It requires understanding the surrounding codebase, identifying meaningful defects, and providing useful feedback that developers can act upon.

This research direction emphasizes the distinction between:

- Generating review comments.
- Detecting actual software defects.
- Delivering reliable feedback in real development environments.

## Proposed Research Approach

The research investigates a defect-focused automated code review pipeline consisting of the following components.

### 1. Repository Context Extraction

Relevant code context is extracted from the repository to provide LLMs with information beyond the immediate code changes.

### 2. Code Slicing

Static analysis and code slicing techniques are investigated to identify relevant dependencies and contextual information required for defect detection.

### 3. Multi-Role LLM Analysis

A multi-role LLM framework is explored to improve the identification and inclusion of important software defects.

### 4. False Positive Filtering

A filtering mechanism is investigated to reduce irrelevant comments, incorrect predictions, hallucinations, and unnecessary review feedback.

### 5. Human-Centered Review Integration

Generated feedback should be aligned with relevant code locations and integrated into practical software development workflows.

## Evaluation Strategy

A central focus of this research is the empirical evaluation of automated code review systems.

Potential evaluation dimensions include:

| Metric / Dimension | Purpose |
|---|---|
| Precision | Measuring the correctness of detected defects. |
| Recall | Measuring the proportion of actual defects identified. |
| F1-Score | Balancing precision and recall. |
| False Alarm Rate | Measuring irrelevant or incorrect review comments. |
| Key Bug Inclusion | Evaluating the detection of important defects. |
| Localization Accuracy | Evaluating whether feedback points to the relevant code location. |

The evaluation strategy will consider comparisons between baseline LLM approaches and context-aware or multi-role approaches.

## Research Roadmap

The project is planned to evolve through the following stages:

- [x] Initial literature review and research topic selection
- [x] Academic presentation and conceptual research analysis
- [ ] Extended literature review and research question formulation
- [ ] Dataset identification and preprocessing
- [ ] Baseline implementation
- [ ] Code slicing and context extraction
- [ ] Multi-role LLM implementation
- [ ] False positive filtering
- [ ] Experimental evaluation and ablation studies
- [ ] Result analysis and research documentation
- [ ] Preparation of a potential research publication

## Repository Structure

```text
LLM-Automated-Code-Review/
│
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
│
├── presentation/
│   ├── presentation.pdf
│   └── figures/
│
├── literature/
│   ├── related-work.md
│   ├── paper-summaries.md
│   └── references.bib
│
├── docs/
│   ├── research-overview.md
│   ├── research-questions.md
│   └── methodology.md
│
├── src/
│   ├── data_processing/
│   ├── code_slicing/
│   ├── llm_analysis/
│   ├── multi_agent/
│   └── filtering/
│
├── datasets/
│   └── README.md
│
├── experiments/
│   ├── baseline/
│   ├── proposed_method/
│   └── evaluation/
│
├── notebooks/
│
├── results/
│   └── README.md
│
└── tests/
```

*The repository structure represents the planned organization of the project and will evolve as implementation progresses.*

## Current Status

**Research and literature review in progress.**

The current stage focuses on understanding existing research, identifying methodological challenges, and developing a foundation for future implementation and empirical evaluation.

Implementation, datasets, and experimental results will be added progressively as the research advances.

## Key References

1. Lu, J., Jiang, L., Li, X., Fang, J., Zhang, F., Yang, L., & Zuo, C. (2025). *Towards Practical Defect-Focused Automated Code Review*. Proceedings of the 42nd International Conference on Machine Learning (ICML 2025).

2.Are LLMs reliable code reviewers? systematic overcorrection in requirement conformance judgement
Haolin Jin1 · Huaming Chen
Received: 28 February 2026 / Accepted: 14 June 2026 / Published online: 26 June 2026

3. BitsAI-CR: Automated Code Review via LLM in Practice Authors: Tao Sun, Jian Xu, Yuanpeng Li, Zhao Yan, Ge Zhang, Lintao Xie, Lu Geng, Zheng Wang, Yueyan Chen, Qin Lin, FSE Companion '25: Proceedings of the 33rd ACM International Conference on the Foundations of Software Engineering
https://doi.org/10.1145/3696630.3728552

4. Sadowski, C., et al. (2018). *Modern Code Review: A Case Study at Google*. Proceedings of the 40th International Conference on Software Engineering: Software Engineering in Practice (ICSE-SEIP).


## Academic Context

This repository originates from an academic study in Advanced Software Engineering and is intended to develop into a research-oriented software project.

The long-term objective is to investigate, implement, and empirically evaluate approaches for improving the reliability and practical effectiveness of LLM-based automated code review.

## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.
