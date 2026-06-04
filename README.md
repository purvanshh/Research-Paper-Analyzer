# Research Paper Analyzer using Agentic Workflow in n8n

## Overview

Research Paper Analyzer is an AI-powered agentic workflow built using n8n that automates the analysis of research papers. The workflow accepts a research paper PDF, extracts its content, classifies the paper, generates a structured summary, verifies the quality of the analysis, identifies research gaps, creates a learning roadmap, stores results in Google Sheets, and sends a formatted report through email.

This project demonstrates how multiple AI agents can collaborate with deterministic workflow logic to solve a real-world research and learning problem.

## Demo Video

[![Research Paper Analyzer Agentic Workflow](https://cdn.loom.com/sessions/thumbnails/ec9dde2bfa4a43298268b4a81d3fd722-c65eef769cc8bdc4.gif)](https://www.loom.com/share/ec9dde2bfa4a43298268b4a81d3fd722)

*Click the image above to watch the walkthrough of the n8n agentic workflow.*

---

# Problem Statement

Students and researchers often spend significant time reading research papers to understand their objectives, methodologies, findings, and future research directions.

The process becomes challenging because:

* Research papers are often lengthy and technical.
* Identifying key insights requires significant effort.
* Finding research gaps and future work opportunities is time-consuming.
* Beginners struggle to create a structured learning path for unfamiliar topics.

The goal of this project is to automate this process and provide actionable insights from research papers in a structured format.

---

# Solution

The workflow uses multiple specialized AI agents to analyze a research paper and generate:

* Paper classification
* Research summary
* Confidence score
* Research gaps
* Learning roadmap
* Email report
* Google Sheets record

The system combines AI reasoning with deterministic workflow control to ensure reliable and explainable outputs.

---

# Workflow Architecture

```text
Research Paper Upload
        ↓
Extract PDF Text
        ↓
PDF Validation Gateway
        ↓
Classifier Agent
        ↓
Summary Agent
        ↓
Verifier Agent
        ↓
Confidence Routing Gateway
        ↓
Gap Finder Agent
        ↓
Roadmap Agent
        ↓
Store in Google Sheets
        ↓
Send Email Report
```

---

# Agent Roles

## 1. Classifier Agent

### Purpose

Classifies the uploaded research paper.

### Output

```json
{
  "title": "",
  "domain": "",
  "difficulty": "",
  "paper_type": ""
}
```

### Responsibilities

* Identify paper title
* Determine research domain
* Estimate difficulty level
* Identify paper category

---

## 2. Summary Agent

### Purpose

Extracts key information from the paper.

### Output

```json
{
  "objective": "",
  "methodology": "",
  "dataset": "",
  "results": "",
  "limitations": ""
}
```

### Responsibilities

* Understand research objectives
* Identify methodology
* Extract datasets
* Summarize findings
* Capture limitations

---

## 3. Verifier Agent

### Purpose

Evaluates the quality and completeness of the generated summary.

### Output

```json
{
  "confidence": 90,
  "issues": []
}
```

### Responsibilities

* Validate generated summary
* Measure confidence level
* Detect missing information

---

## 4. Gap Finder Agent

### Purpose

Identifies future research opportunities and unresolved challenges.

### Output

```json
{
  "gaps": [
    "...",
    "...",
    "..."
  ]
}
```

### Responsibilities

* Find research gaps
* Suggest future work directions
* Identify limitations in current approaches

---

## 5. Roadmap Agent

### Purpose

Generates a structured learning roadmap.

### Output

```json
{
  "week1": "",
  "week2": "",
  "week3": "",
  "week4": ""
}
```

### Responsibilities

* Create learning plan
* Recommend progression path
* Help users understand required concepts

---

# AI Components

The following nodes use AI reasoning:

* Classifier Agent
* Summary Agent
* Verifier Agent
* Gap Finder Agent
* Roadmap Agent

These agents perform:

* Classification
* Information extraction
* Summarization
* Validation
* Research analysis
* Planning

---

# Deterministic Components

The following nodes use deterministic logic:

## PDF Validation Gateway

Checks whether extracted text is sufficient for processing.

Condition:

```text
Text Length > 100
```

If false:

```text
Manual Review Required
```

---

## Confidence Routing Gateway

Checks the confidence score returned by the Verifier Agent.

Condition:

```text
Confidence ≥ 70
```

If false:

```text
Human Review Required
```

---

## Google Sheets Integration

Stores:

* Title
* Domain
* Difficulty
* Summary
* Findings
* Research Gaps
* Learning Roadmap
* Confidence Score

---

## Gmail Integration

Sends a formatted research analysis report to the user.

---

# Technologies Used

* n8n
* OpenAI GPT-4o Mini
* Google Sheets API
* Gmail API
* PDF Text Extraction

---

# Sample Output

## Classification

```json
{
  "title": "LIMA: Fine-grained Lineage Tracing and Reuse in Machine Learning Systems",
  "domain": "Machine Learning",
  "difficulty": "Advanced"
}
```

## Confidence Score

```text
90%
```

## Research Gaps

* Multi-location caching support
* Unified memory management
* Enhanced debugging and fairness tracking

## Learning Roadmap

* Week 1: ML Fundamentals
* Week 2: Advanced ML Concepts
* Week 3: Lineage Tracing Systems
* Week 4: Experimental Analysis and Future Directions

---

# Key Agentic Design Concepts Demonstrated

This project demonstrates:

* Task decomposition
* Specialized agent roles
* Structured JSON outputs
* AI reasoning
* Deterministic routing
* Validation gates
* Human-in-the-loop review
* Tool integration
* Multi-stage workflow orchestration

---

# Future Improvements

* Multi-paper comparison
* Citation extraction
* Research recommendation engine
* Semantic search across analyzed papers
* Research trend analysis
* Integration with academic databases
* Knowledge graph generation

---

# Conclusion

This project demonstrates how agentic workflows can automate research paper analysis by combining multiple AI agents with deterministic workflow logic. The system transforms lengthy research papers into structured, actionable insights while maintaining workflow reliability through validation and routing mechanisms.
