# CivicQueue

**An ML-Based Citizen Complaint Management and Prioritization System**

> East Delta University, Department of Computer Science & Engineering
> Course project, submitted to **Sourav Adhikary** (Lecturer, CSE)

---

## Project Overview

City offices receive complaints about potholes, broken street lights, dirty water, uncollected garbage and many other everyday problems. Most are still handled one by one, in the order they arrive, so urgent problems wait behind minor ones and the same issue is often logged as many separate tickets.

**CivicQueue** is a Python web application that helps an office decide which complaints to handle first. It classifies each complaint, merges duplicate reports, and ranks everything with a transparent priority score that officers can check and override.

### Objectives

1. Sort complaints automatically by **category** and **urgency**.
2. **Combine repeat reports** into a single issue.
3. **Rank complaints** with a 0-100 score that officers can check and override.

---

## Features

- **Citizen portal:** register, log in, submit a complaint (title, description, location) and track its status.
- **Automatic classification:** predicts the category (8 classes) and urgency (low / medium / high) from the complaint text. Citizens can correct the category.
- **Duplicate detection:** compares new complaints with open complaints in the same category and links close matches to the existing one, raising its report count.
- **Priority score (0-100):** built from urgency, category severity, danger keywords, sensitive locations, number of reports and age of the complaint.
- **Priority queue:** a binary max-heap serves the highest score first; ties are served oldest first.
- **Officer workflow:** take the top complaint, change status, assign it and add notes. Scores are recalculated whenever the queue is opened, so older complaints slowly move up.
- **Dashboard:** figures update as complaints are resolved.
- **Role-based access:** citizen, officer and admin roles.

---

## System Workflow

The complaint pipeline (7 steps, 2 decisions). The highlighted step is the core of the system.

![CivicQueue flowchart](docs/flowchart.png)

<details>
<summary>Mermaid version of the same flowchart</summary>

```mermaid
flowchart TD
    A["1. Citizen submits complaint<br/>title, description, location"] --> B["2. ML classifies complaint<br/>category and urgency (TF-IDF)"]
    B --> C{"3. Duplicate?"}
    C -- yes --> D["Link to open complaint<br/>its report count goes up"]
    C -- no --> E["4. Calculate priority score<br/>0-100 from six factors"]
    E --> F["5. Add to priority queue<br/>max-heap, highest score first"]
    D -- queue order updates --> F
    F --> G["6. Officer works top item<br/>update status, add notes"]
    G --> H{"7. Resolved?"}
    H -- no --> F
    H -- yes --> I["Citizen sees the outcome<br/>status and dashboard update"]
    style E fill:#e3edfb,stroke:#2b6fd6,stroke-width:3px
```

</details>

---

## Methodology

| Step | Description |
|------|-------------|
| **Submit** | A citizen registers, logs in and submits a title, description and location. |
| **Classify** | TF-IDF features feed two Logistic Regression models: one for category (8 classes), one for urgency (low, medium, high). |
| **Check for duplicates** | Cosine similarity between the new text and open complaints in the same category. A close match links to the existing complaint. |
| **Score** | A 0-100 score from urgency, category severity, danger keywords, sensitive locations, number of reports and age. |
| **Queue** | Complaints are kept in a binary max-heap, so the highest score comes out first. Equal scores are served oldest first. |
| **Handle** | Officers take the top complaint, update its status, assign it and add notes. |
| **Close** | Once resolved, the citizen sees the new status and the dashboard updates. |

---

## Technologies

| Area | Tools |
|------|-------|
| Language | Python |
| Web framework | Flask |
| Database | SQLite |
| Machine learning | scikit-learn (TF-IDF, Logistic Regression, cosine similarity) |
| Frontend charts | Chart.js |
| Testing | pytest |
| Deployment | gunicorn (deployed online) |

**Security:** citizen / officer / admin roles, hashed passwords and CSRF protection.

---

## Dataset

No suitable public labelled dataset is available, so the project uses a **synthetic dataset of about 4,000 complaints**. This limitation is stated openly, and officers always keep control of the final decision.

---

## Evaluation Plan

- 80/20 train-test split with 5-fold cross-validation
- Metrics: accuracy, precision, recall, F1-score and confusion matrix
- Automated pytest tests for the scoring logic, the queue and access control

---

## Project Status

Proposal and design stage. Implementation is in progress.

---

## Repository Contents

```
.
├── README.md
└── docs/
    ├── Project_Proposal_Citizen_complaint__management_system.docx
    └── flowchart.png
```

---

## Team

| Name | Student ID | GitHub |
|------|-----------|--------|
| Purnachar Dutta | 233015612 | [Purnachar](https://github.com/Purnachar) |
| Ayman Masud Ramim | 233016812 | [RamimAyman007](https://github.com/RamimAyman007) |

**Submitted to:** Sourav Adhikary, Lecturer, Department of CSE, East Delta University
**Date of proposal submission:** 18/11/2026
