<h1 align="center">Haytham Safwat</h1>

<p align="center">
  <strong>Technology Executive &nbsp;·&nbsp; Enterprise Architect &nbsp;·&nbsp; Product Leader</strong><br>
  Cairo, Egypt &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/haythamsafwat/">Connect on LinkedIn</a>
</p>

I’ve spent more than 25 years working across telecom, healthcare, software and real estate. My career has taken me from application support and development to leading product teams, designing enterprise systems and guiding technology change.

My years in support shaped how I design systems. Here’s one question I bring to design reviews.

> **When something goes wrong, how will the people running the business spot it and put it right?**

## Featured projects

| Project | What you can explore |
| --- | --- |
| [Enterprise Architecture Blueprints](https://github.com/HSafwat/enterprise-architecture-blueprints) | Eight case studies with architecture diagrams, integration decisions and recovery tests |
| [School Management System](https://github.com/HSafwat/school-management-system) | A Pre-K–12 product specification with 323 use cases across learning, transport, finance and school operations |
| [Enterprise Data Migration Toolkit](https://github.com/HSafwat/enterprise-data-migration-toolkit) | CSV validation, SQL reconciliation and guarded rollback for receivables |
| [AI Business Automation](https://github.com/HSafwat/ai-business-automation) | Policy retrieval, evidence checks, human approval and an optional local language model |
| [Telecom BSS/OSS Architecture](https://github.com/HSafwat/telecom-bss-oss-architecture) | A runnable plan activation scenario with lost replies and revenue assurance |
| [Enterprise Integration Patterns](https://github.com/HSafwat/enterprise-integration-patterns) | Reliable order delivery across independent databases with duplicate and conflict handling |

### AI Business Automation

**What if eight missing units arrive while finance is reviewing a supplier invoice?** The [approval workflow](https://github.com/HSafwat/ai-business-automation/blob/main/workflow.py) rechecks the evidence and retires the stale proposal before a task can be issued.

The demo combines text classification, BM25 policy retrieval and a human decision. It runs offline with templates and supports retrieval-augmented generation through a local Ollama model. The scenarios use synthetic data and create local review tasks only.

[Four business cases](https://github.com/HSafwat/ai-business-automation/blob/main/CASES.md) · [Architecture](https://github.com/HSafwat/ai-business-automation/blob/main/ARCHITECTURE.md) · [Evaluation](https://github.com/HSafwat/ai-business-automation/blob/main/evaluate.py) · [18 tests](https://github.com/HSafwat/ai-business-automation/blob/main/test_workflow.py)

### Telecom and enterprise integration

When the network activates a subscription and the response disappears, [the order manager](https://github.com/HSafwat/telecom-bss-oss-architecture/blob/main/activation.py) uses the original activation time to protect billing accuracy. When the same failure occurs after a warehouse commits an order, [the fulfillment example](https://github.com/HSafwat/enterprise-integration-patterns/blob/main/delivery.py) shows how to keep a retry from creating a second pick ticket.

### School Management System

I designed a Pre-K–12 platform that connects student records, an embedded learning management system, school transport and finance. The [product backlog](https://github.com/HSafwat/school-management-system/blob/main/BACKLOG.md) covers **80 epics and 323 use cases** across 11 domains.

One design question illustrates why these systems need to work together. **If a child stays for a club instead of taking the bus, who confirms the change and who can collect them?** The [dismissal walkthrough](https://github.com/HSafwat/school-management-system/blob/main/TRANSPORT.md) follows the handoff from the classroom to the club, including what staff do when the bus crew is offline.

[Explore the architecture](https://github.com/HSafwat/school-management-system/blob/main/ARCHITECTURE.md) &nbsp; · &nbsp; [Enrollment and learning](https://github.com/HSafwat/school-management-system/blob/main/LEARNING.md) &nbsp; · &nbsp; [Fees and refunds](https://github.com/HSafwat/school-management-system/blob/main/FINANCE.md) &nbsp; · &nbsp; [Purchasing and payroll](https://github.com/HSafwat/school-management-system/blob/main/OPERATIONS.md) &nbsp; · &nbsp; [Eight Python checks](https://github.com/HSafwat/school-management-system/blob/main/test_scenarios.py)

### Enterprise Data Migration Toolkit

**Can a migration balance to the last pound and still bill the wrong customers?** I built a Python and SQLite toolkit to test that question with synthetic receivables from telecom, real estate and school finance.

The [quick start](https://github.com/HSafwat/enterprise-data-migration-toolkit#quick-start) walks through a CSV load, a correction and a rollback. The toolkit checks each invoice against its payer, currency, amount and due date. It blocks rollback if the target has changed since the last load.

[Migration script](https://github.com/HSafwat/enterprise-data-migration-toolkit/blob/main/migrate.py) &nbsp; · &nbsp; [Reconciliation SQL](https://github.com/HSafwat/enterprise-data-migration-toolkit/blob/main/reconcile.sql) &nbsp; · &nbsp; [Three business cases](https://github.com/HSafwat/enterprise-data-migration-toolkit/blob/main/CASES.md) &nbsp; · &nbsp; [Cutover and rollback guide](https://github.com/HSafwat/enterprise-data-migration-toolkit/blob/main/RUNBOOK.md) &nbsp; · &nbsp; [13 integration tests](https://github.com/HSafwat/enterprise-data-migration-toolkit/blob/main/test_migration.py)

### Enterprise Architecture Blueprints

In [these eight case studies](https://github.com/HSafwat/enterprise-architecture-blueprints), I use fictional data to explore real operational problems. Each case includes a system map, a sequence diagram and a way to test recovery.

| Case study | Business question |
| --- | --- |
| [Telecom activation](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/01-telecom.md) | The network activated a line but the reply was lost. How can the branch confirm service without billing twice? |
| [Property collections](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/02-collections.md) | A buyer paid, but the ERP is offline. Should the collections team send a reminder? |
| [Clinic scheduling](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/03-scheduling.md) | The app and call center both see the last slot. Which patient gets a confirmed booking? |
| [CRM–ERP integration](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/05-crm-erp.md) | A payment arrives during a property upgrade. How do we protect the buyer’s credit before releasing the old unit? |
| [Billing migration](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/06-data-migration.md) | Account counts and totals match. What could still justify stopping the cutover? |
| [API gateway design](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/07-api-gateway.md) | A dealer floods the catalog with requests. Can the workshop still reserve the last brake kit? |
| [AI invoice review](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/08-ai-automation.md) | A receipt arrives after AI drafts a supplier dispute. How do we stop an outdated message from going out? |
| [Multi-tenant SaaS](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/09-multi-tenant-saas.md) | A teacher loses access while a report is queued. What prevents a later download? |

**Explore further** &nbsp;·&nbsp; [Compare 16 integration patterns](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/04-integration-patterns.md) &nbsp;·&nbsp; [Run the Python payment recovery demo](https://github.com/HSafwat/enterprise-architecture-blueprints/blob/main/payment_recovery.py)

## More projects

| Area | Business decision |
| --- | --- |
| [Real Estate Digital Transformation](https://github.com/HSafwat/real-estate-digital-transformation) | How can a developer switch units without losing buyer credit? |
| [Database Administration Toolkit](https://github.com/HSafwat/database-administration-toolkit) | Which read-only checks help investigate a slow month-end close? |
| [SaaS Product Accelerator](https://github.com/HSafwat/saas-product-accelerator) | How do shared services enforce per-tenant access and usage limits? |
| [Technical Pre-Sales Playbook](https://github.com/HSafwat/technical-presales-playbook) | Which evidence should determine scope, pilot acceptance and pricing? |
| [Business Process Reengineering](https://github.com/HSafwat/business-process-reengineering) | Can a team reduce refund delays while preserving independent approval? |
| [Operations Research Use Cases](https://github.com/HSafwat/operations-research-use-cases) | Which assignment, production mix or sales portfolio makes best use of constrained capacity? |

## The decisions I work on

| Area | Questions I help teams answer |
| --- | --- |
| **Enterprise architecture** | Which system owns the customer record? Where should CRM, ERP and billing exchange data? |
| **Product and pre-sales** | Which customer problem is worth solving first? What would a pilot need to prove? |
| **Migration and cutover** | How do we verify balances and service continuity? What would trigger a rollback? |
| **Automation and AI** | Which decisions can we automate safely? When should a person review an exception? |

## An example from billing migration

[Reproduce this discrepancy with the telecom sample](https://github.com/HSafwat/enterprise-data-migration-toolkit/blob/main/CASES.md#1--telecom-billing-cutover)

A migration can pass two common checks and still leave customers with the wrong balances. In this illustrative example, both systems report two accounts and a total of EGP 1,000.

| Account | Original balance | Migrated balance | Difference |
| :--- | ---: | ---: | ---: |
| A | 750 | 700 | −50 |
| B | 250 | 300 | +50 |
| **Total (EGP)** | **1,000** | **1,000** | **0** |

I’d reconcile each account before approving cutover. Here, the two errors cancel each other out in the total. Both need investigation.

<details>
<summary><strong>Run the reconciliation query</strong> · PostgreSQL or SQLite</summary>

```sql
WITH original(account_id, balance_egp) AS (
    VALUES ('A', 750), ('B', 250)
),
migrated(account_id, balance_egp) AS (
    VALUES ('A', 700), ('B', 300)
),
accounts AS (
    SELECT account_id FROM original
    UNION
    SELECT account_id FROM migrated
)
SELECT a.account_id,
       o.balance_egp AS original_egp,
       m.balance_egp AS migrated_egp,
       m.balance_egp - o.balance_egp AS difference_egp
FROM accounts a
LEFT JOIN original o ON o.account_id = a.account_id
LEFT JOIN migrated m ON m.account_id = a.account_id
WHERE o.balance_egp IS NULL
   OR m.balance_egp IS NULL
   OR m.balance_egp <> o.balance_egp
ORDER BY a.account_id;
```

The query returns both discrepancies and also flags missing balances. It assumes one balance per account in a single currency. For a live migration, I’d first verify unique account keys, matching currencies and a common cutoff time.

</details>

## Platforms and tools

- **Enterprise applications** — SAP, Oracle, Microsoft Dynamics 365, telecom billing and charging systems
- **Integration and automation** — REST APIs, TM Forum Open APIs, webMethods, Power Automate
- **Data** — Oracle Database, PostgreSQL, SQL Server, MySQL, MariaDB
- **Architecture and process design** — UML, BPMN, Mermaid, draw.io

I’m always interested in comparing notes on enterprise modernization, product strategy and the practical use of AI in business operations. [Reach me on LinkedIn](https://www.linkedin.com/in/haythamsafwat/).
