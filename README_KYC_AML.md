# KYC & AML Compliance Workflow Simulation

**Tools:** Microsoft Excel · Regulatory Framework: FinCEN / BSA / USA PATRIOT Act  
**Role Relevance:** Personal Banker · Retail Banking · Compliance Associate  
**Author:** Purav Soni · [LinkedIn](https://www.linkedin.com/in/purav-soni-2003662b9/)

---

## Overview

This project simulates the Know Your Customer (KYC) onboarding and Anti-Money Laundering (AML) transaction monitoring workflows used in real retail banking branches. It was built to demonstrate compliance awareness and practical knowledge of regulatory procedures required for personal banker roles.

Every personal banker is responsible for collecting customer identification, verifying documentation, and flagging suspicious activity. This workbook replicates those processes using Excel logic, automated alerts, and a regulatory decision framework.

---

## Workbook Structure

### Sheet 1 — KYC Onboarding Tracker
A 15-step onboarding checklist for 10 simulated customer profiles.

**Features:**
- Automated **KYC Status** formula that evaluates each customer as `APPROVED`, `PENDING — DOCS MISSING`, or `ESCALATE TO COMPLIANCE`
- Red-flag highlighting for **Politically Exposed Persons (PEP)** and **high-risk occupations** (cash businesses, government officials, import/export dealers)
- Color-coded status column: green = approved, yellow = pending, red = escalation required
- Live summary dashboard counting total customers, approvals, pending cases, escalations, and PEP flags

**KYC Logic Applied:**
| Condition | Outcome |
|---|---|
| ID verified + Address verified + No PEP + No high-risk occupation | APPROVED |
| PEP status = Yes OR (high-risk occupation + missing docs) | ESCALATE TO COMPLIANCE |
| Any verification field missing | PENDING — DOCS MISSING |

---

### Sheet 2 — AML Transaction Monitor
Real-time transaction screening for 12 simulated transactions across customer accounts.

**Features:**
- Automated **CTR flag** (Currency Transaction Report) for cash transactions ≥ $10,000
- **Structuring detection** flag for transactions between $9,000–$9,999 (federal crime under 31 U.S.C. § 5324)
- **Rapid succession flag** for 3+ transactions within 24 hours
- AML Alert Level assigned as `HIGH`, `MEDIUM`, or `LOW` based on combined rule evaluation
- Color-coded alert column for instant visual triage

---

### Sheet 3 — AML Decision Framework
A step-by-step escalation decision tree and regulatory reference guide.

**Contents:**
- 5-step AML escalation flowchart (transaction received → CTR check → structuring check → rapid succession → customer risk profile → source of funds)
- Reference table for CTR, SAR, PEP, BSA, and Structuring definitions
- Filing timelines: CTR within 15 days, SAR within 30 days of detection

---

## Regulatory Background

| Term | Definition |
|---|---|
| **CTR** | Currency Transaction Report — required for cash transactions ≥ $10,000 |
| **SAR** | Suspicious Activity Report — filed when structuring or unusual patterns are detected |
| **KYC** | Know Your Customer — identity verification required at account opening |
| **PEP** | Politically Exposed Person — requires Enhanced Due Diligence (EDD) |
| **BSA** | Bank Secrecy Act — primary U.S. AML law |
| **Structuring** | Breaking transactions below $10,000 threshold to avoid CTR — federal crime |

---

## Key Skills Demonstrated

- Knowledge of real bank compliance procedures used during account opening
- Understanding of FinCEN reporting thresholds and SAR/CTR filing requirements
- Excel automation: IF/AND/OR logic, COUNTIF, conditional formatting, data validation
- Risk assessment thinking: PEP identification, occupation risk scoring, transaction pattern analysis
- Clear documentation of regulatory workflows relevant to personal banker roles

---

## How to Use

1. Open `KYC_AML_Compliance_Simulation.xlsx`
2. Navigate to **KYC Onboarding Tracker** — review customer statuses (column L)
3. Navigate to **AML Transaction Monitor** — review alert levels (column J)
4. Navigate to **AML Decision Framework** — follow the step-by-step escalation tree
5. Modify customer data in sheets 1 & 2 — all formulas and alerts update automatically
