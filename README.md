# ProcureFlow – Intelligent Procurement Automation

### UiPath RPA | E-commerce Research · Budget Validation · Excel Reporting · Email-Based Approval

![UiPath](https://img.shields.io/badge/UiPath-RPA-FA4616?style=for-the-badge&logo=uipath&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-Quotation%20Reporting-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Amazon](https://img.shields.io/badge/Amazon.de-Product%20Research-FF9900?style=for-the-badge&logo=amazon&logoColor=black)
![Automation](https://img.shields.io/badge/Automation-Approval%20Workflow-5E5E5E?style=for-the-badge)

> **An RPA procurement workflow designed to research requested products on Amazon.de, prepare an Excel quotation, validate the total against a €2,600 budget, and manage manager approval before adding approved products to the shopping cart.**

---
## Demonstration
https://github.com/user-attachments/assets/1acff655-318c-4d4f-81f2-ae0983d9efb9


---

## 📌 Overview

Manual procurement research can involve repeatedly searching for products, comparing prices, preparing quotations, checking budget limits, and following up for approval.

**ProcureFlow** describes a UiPath-based automation for this process. It takes a product request from a manager, researches the requested items on Amazon.de, records product details and prices in Excel, calculates the total cost, and sends the quotation for review.

When the quotation exceeds the available budget, the workflow requests a decision from the manager. If the quotation is rejected, the robot researches equivalent alternatives, updates the quotation, and submits it again. Products are added to the shopping cart only after explicit manager confirmation.

### Process at a glance

```text
Manager's Product Request
          │
          ▼
  Research Products on
       Amazon.de
          │
          ▼
 Capture Product Details
     and Prices in Excel
          │
          ▼
 Calculate Quotation Total
          │
          ▼
   Check €2,600 Budget
          │
     ┌────┴─────┐
     │          │
 Within       Over
 Budget       Budget
     │          │
     │          ▼
     │    Request Manager
     │       Approval
     │          │
     │     ┌────┴─────┐
     │     │          │
     │  Approved   Rejected
     │     │          │
     │     │          ▼
     │     │   Find Equivalent
     │     │     Alternatives
     │     │          │
     │     │          ▼
     │     │   Update Quotation
     │     │          │
     │     └────┬─────┘
          ▼
  Explicit Final Confirmation
          │
          ▼
    Add Products to Cart
```

---

## 🎯 Aim & Objectives

### Aim

To automate a product procurement and quotation workflow using UiPath, reducing repetitive manual research and supporting budget-aware purchasing decisions.

### Objectives

- Read a manager's product request from email.
- Search for the requested products on Amazon.de.
- Capture product names/models and displayed prices.
- Store the collected information in an Excel quotation.
- Calculate the total and compare it with the €2,600 budget.
- Send the quotation to the manager for review.
- Handle approval or rejection through email.
- Research equivalent alternatives when a quotation is rejected.
- Update and resubmit the quotation until a decision is received.
- Add products to the shopping cart only after explicit confirmation.

---

## 🔄 End-to-End Workflow

The process is divided into three main automation stages, followed by the final confirmation action.

### Stage 1 — Product Research & Initial Quotation

**Purpose**

Collect the requested product information and prepare an initial cost estimate.

**Workflow**

```text
Manager's Email
      ↓
Extract Product Request
      ↓
Open Amazon.de
      ↓
Search Requested Products
      ↓
Capture Product Name / Model / Price
      ↓
Write Details to Excel
      ↓
Calculate Total Cost
      ↓
Compare with €2,600 Budget
```

**Information captured**

| Field | Description |
|---|---|
| Product | Requested product name |
| Model | Identified product model or variant |
| Price | Displayed product price |
| Quantity | Requested quantity, where provided |
| Line Total | Price multiplied by quantity |
| Quotation Total | Sum of all line totals |

The Excel quotation provides a consolidated view of the products and estimated purchase cost.

### Stage 2 — Quotation Submission & Manager Decision

**Purpose**

Send the quotation to the manager and process the response.

The robot sends the Excel quotation by email and waits for the manager's decision.

The workflow distinguishes between:

- **Approval:** proceed according to the manager's confirmation and the final quotation.
- **Rejection:** start another research iteration and identify equivalent alternatives.
- **Unclear or missing response:** pause for clarification rather than assuming approval.

The example assignment uses a budget of **€2,600**. A quotation total of **€2,619** is an example of an over-budget result that requires an approval decision.

### Stage 3 — Alternative Product Research & Revised Quotation

**Purpose**

Revise an over-budget or rejected quotation by researching equivalent product alternatives.

**Workflow**

```text
Manager Rejects Quotation
          ↓
Identify Products to Replace
          ↓
Search Equivalent Alternatives
          ↓
Compare Model and Price
          ↓
Update Excel Quotation
          ↓
Recalculate Total
          ↓
Resubmit Revised Quotation
          ↓
Wait for Manager Decision
```

**Illustrative example**

| Original selection | Alternative selection |
|---|---|
| MacBook Air M1 | MacBook Air M2 |

The example demonstrates model substitution to reduce the quotation cost. The alternative must still satisfy the manager's product requirements; a lower price alone does not establish equivalence.

The research and approval cycle can repeat until the manager accepts a quotation.

### Final Step — Explicit Confirmation & Add to Cart

After the manager explicitly confirms the latest quotation, the robot adds the corresponding approved products to the Amazon.de shopping cart.

**Control condition:** the cart action must use the products and prices from the latest confirmed quotation. The automation does not place an order, enter payment details, or complete checkout.

---

## 🧠 Decision Logic

The workflow uses the quotation total and the manager's response to decide the next action.

| Condition | Automation action |
|---|---|
| Total is within €2,600 | Submit quotation and obtain manager confirmation |
| Total exceeds €2,600 | Request manager approval |
| Manager rejects quotation | Research equivalent alternatives and prepare a revised quotation |
| Manager approves a quotation | Wait for explicit final confirmation if not already provided |
| Manager explicitly confirms latest quotation | Add the confirmed products to the cart |
| Response is missing or ambiguous | Pause and request clarification |

**Important:** Being within budget does not, by itself, authorize the robot to add products to the cart. Explicit manager confirmation is required.

---

## 🛠️ Technology Stack

### RPA & Automation
- UiPath Studio
- UiPath workflow automation
- Browser automation

### Product Research
- Amazon.de
- Product and model identification
- Displayed-price extraction

### Reporting
- Microsoft Excel
- Structured quotation data
- Total and line-item calculations

### Communication & Approval
- Email-based product requests
- Quotation submission
- Manager approval/rejection handling
- Final confirmation

---

## 📊 Expected Process Benefits & KPIs

The assignment identifies the following process measures for evaluating the automation:

| KPI | What it measures |
|---|---|
| Time per iteration | Time required to research products and prepare or revise a quotation |
| Error rate | Frequency of incorrect or missing product and quotation details |
| Data accuracy | Correctness of captured product models, prices, and calculated totals |

These are evaluation dimensions, not quantified results. Actual improvements should be reported only after comparing measured manual and automated runs.

---

## 🏢 Process Architecture

```text
Email Request
     │
     ▼
UiPath Orchestrator / Workflow
     │
     ├── Read Request
     │
     ├── Amazon.de Browser Research
     │       └── Product / Model / Price
     │
     ├── Excel Quotation
     │       └── Line Totals / Grand Total
     │
     ├── Budget Validation
     │
     ├── Email Approval Loop
     │       ├── Approved
     │       └── Rejected → Alternative Research
     │
     └── Explicit Confirmation
             │
             ▼
       Add Approved Items
          to Shopping Cart
```

---

## ⚠️ Validation & Limitations

- Product prices and availability can change between research and purchase.
- Amazon page layouts and product listings may change, affecting browser automation.
- Similar product names do not guarantee equivalent specifications.
- The manager's approval response must be interpreted unambiguously.
- The quotation should be recalculated after every product substitution.
- The cart must reflect the latest explicitly confirmed quotation.
- The workflow should stop for human review if a product, price, alternative, or approval response cannot be identified reliably.

### Scope boundary

This project covers product research, quotation preparation, budget validation, email-based approval, alternative selection, and adding confirmed products to the cart. It does **not** authorize checkout or payment.

---

## 🚀 Possible Future Improvements

- Add robust selectors and recovery logic for changing product pages.
- Validate product specifications before accepting an alternative.
- Record timestamps and quotation versions for each approval iteration.
- Add exception handling for unavailable products and missing prices.
- Maintain an audit log of manager decisions and cart actions.
- Add automated test cases for budget boundaries and approval scenarios.
- Use approved APIs or compliant data-access methods where available.

---

## 📁 Repository Structure

```text
ProcureFlow-RPA/
│
├── README.md
├── .gitignore
├── LICENSE
│
├── docs/
│   ├── process-workflow.md
│   ├── test-cases.md
│   └── implementation-notes.md
│
├── templates/
│   ├── purchase-request-template.csv
│   ├── quotation-template.csv
│   └── email-templates.md
│
├── data/
│   └── .gitkeep
│
└── uipath/
    └── ProcureFlow/
        └── [UiPath project files to be added]
```

---

## 🔒 Data & Operational Considerations

- Do not commit personal email content, credentials, access tokens, or account information.
- Do not store sensitive manager or customer information in public sample files.
- Use synthetic product requests and sample quotations for demonstrations.
- Keep approval records and quotation versions traceable.
- Require explicit confirmation before any cart modification.

---

## 🏁 Conclusion

ProcureFlow demonstrates how UiPath can coordinate product research, quotation generation, budget checks, email communication, and iterative alternative selection in a procurement workflow.

The central control is the **manager approval loop**: rejected quotations trigger alternative research and recalculation, while only explicit confirmation of the latest quotation allows the robot to add products to the cart.

> **Product Research → Excel Quotation → Budget Validation → Manager Approval → Alternative Selection → Final Confirmation → Add to Cart**

---

## 🎓 Project

**Project:** ProcureFlow – Intelligent Procurement Automation  
**Domain:** Robotic Process Automation (RPA)  
**Platform:** UiPath  
**Product Research:** Amazon.de  
**Budget Example:** €2,600

---

<div align="center">

### UiPath RPA · Product Research · Excel Reporting · Budget Validation · Approval Automation

**Automating procurement research with a controlled, approval-based workflow**

</div>
