# Volta Coffee Roasters — AI-assisted order preparation

**[English](README.md) | [Deutsch](README.de.md)**

An n8n learning project that turns multilingual wholesale order text into structured data, applies fixed checks, and prepares either a Gmail draft or an internal Slack message. It combines LLM interpretation with deterministic validation and human control over customer communication.

**Author:** Marko Peros · **Course:** MSIT / Masterschool, First Automations and Agent Concepts · **Period:** November–December 2026

This is a course-provided business scenario, not a commercial client deployment. The course was completed and the project submitted; no certificate or assessment result is claimed here. The published workflow is a sanitised configuration template, not a hosted demo or a production-ready service.

## The problem

In the scenario, a coffee roaster receives roughly 20 wholesale orders a week in different languages and formats. Staff must identify customers, products, quantities and special requests. The goal is to prepare routine orders while making uncertainty visible for a person to resolve.

## What I implemented

- A form-based n8n workflow using Airtable customer and product records, Gmail drafts, Slack notifications and two LLM steps via OpenRouter.
- Catalogue-constrained extraction of product references and quantities; German translations for input outside German and English, while preserving the original text.
- JavaScript checks for customer identity, catalogue matches, availability and valid quantities, plus comparison with recorded ordering patterns.
- A bounded classification step followed by validation of its JSON output and fixed routing. The LLM does not call Gmail or Airtable tools directly.
- Documented tests, corrections and limitations. The project used self-hosted n8n on an Oracle server set up together during the learning work; this repository contains no server access or deployment configuration.

## How it works

```mermaid
flowchart TD
    A[Order form] --> B{Input valid?}
    B -->|No| X[Record clarification and notify Slack]
    B -->|Yes| C[Load Airtable product catalogue]
    C --> D[LLM extracts order and optional translation]
    D --> E{Customer found?}
    E -->|No| X
    E -->|Yes| F[Check products, availability and quantities]
    F --> G[Compare quantities with customer pattern]
    G --> H[LLM selects one bounded route]
    H --> I{Decision format and checks valid?}
    I -->|No| J[Internal warning and technical stop]
    I -->|Yes| K{Classification}
    K -->|standard| L[Gmail draft then Airtable record]
    K -->|needs_review| M[Airtable record then Slack review]
    K -->|needs_clarification| N[Airtable record then Slack clarification]
```

This is a high-level view of the submitted JSON, including the agent stage. The earlier overview screenshot from the submission shows the rule-based comparison path and is not used as the current architecture diagram.

| Classification | Output | Stored status |
| --- | --- | --- |
| `standard` | Gmail draft for human approval | `draft_created` |
| `needs_review` | Internal Slack review message | `pending_review` |
| `needs_clarification` | Internal Slack clarification message | `pending_clarification` |

Invalid input and unknown customers also have dedicated clarification branches. Invalid agent output goes to a technical warning and stop. **No customer reply is sent automatically.**

## Technology and design choices

**n8n · Airtable · Slack · Gmail · OpenRouter · JavaScript · JSON**

The submitted workflow selects `google/gemini-3.1-flash-lite` for both LLM steps. This records the model used in the project; availability and behaviour in another environment are not guaranteed.

The first LLM interprets language. Product and quantity checks remain explicit logic. The second LLM evaluates context and returns exactly `classification`, `tool` and `reason`. A code node checks allowed values and their mapping; `standard` also has to pass the fixed customer, product, availability and quantity checks. Customer replies remain drafts.

“Agent” here means this bounded LLM decision implemented with a **Basic LLM Chain**. It has no autonomous loop, memory or direct external-action tools. The rule-based comparison node and the deliberate invalid-output test node remain disconnected from the normal execution path, as in the submitted export.

## Recorded testing

The submission documents ten supplied cases, each run three times on 30 November 2026:

| Case | Scenario | Expected class | Recorded class/status matches |
| --- | --- | --- | --- |
| 01 | Usual House Blend quantity | `standard` | 3/3 |
| 02 | Explicit order in Portuguese | `standard` | 3/3 |
| 03 | Two explicit products and quantities | `standard` | 3/3 |
| 04 | Substitution request and delivery date | `needs_review` | 3/3 |
| 05 | Quantity change and unspecified single-origin | `needs_review` | 3/3 |
| 06 | Product unavailable | `needs_review` | 3/3 |
| 07 | “The usual” without items or quantities | `needs_clarification` | 3/3 |
| 08 | Unclear quantities/confirmation | `needs_clarification` | 3/3 |
| 09 | Normal quantity with urgent delivery | `needs_review` | 3/3 |
| 10 | Changed quantity for an event | `needs_review` | 3/3 |

All 30 recorded classifications and Airtable status values matched the supplied expectations. **This is not a general accuracy claim.** Not every output field or absence of unwanted side effects was independently evidenced in every run. The series preceded the final addition of keyword-based urgency/change checks; four targeted follow-up runs on that revised version retained the expected routes.

Further documented checks covered an unknown customer with Croatian input, an intentionally invalid agent route, the resulting Slack warning and stop, and a return to the normal path. Corrections included Markdown fences around JSON, a missing/false availability value, a field-name typo and an overly cautious interpretation of “the usual”. These are historical project results, not a fresh execution of the public template.

## Inspecting or adapting the workflow

1. Download [`workflow/Volta_Bestellungen.vorlage.json`](workflow/Volta_Bestellungen.vorlage.json) and import it into your own n8n instance using **Import from File**. See the [official n8n import/export documentation](https://docs.n8n.io/workflows/export-import/).
2. Keep the workflow inactive while configuring it. Node labels, expressions and prompts deliberately remain in German to preserve the original implementation.
3. Configure your own Airtable, Slack, Gmail and OpenRouter credentials in the corresponding nodes. Replace every `YOUR_...` resource placeholder and reselect the base, tables and Slack channel in n8n.
4. Recreate the data structure below and check every mapping. The course seed data and ten original input payloads are not included in this repository, so the historical results cannot be reproduced from these files alone.
5. Inspect the chosen model, node compatibility and credential scopes for your environment. No specific n8n application version was established from the submission; the export retains the node `typeVersion` values. End-to-end import and execution of this sanitised template have not been verified on a clean instance.

### Airtable fields used by the workflow

| Table | Fields referenced |
| --- | --- |
| `Customers` | `customer_id`, `email`, `usual_pattern` |
| `Products` | `product_id`, `name`, `type`, `in_stock` |
| `Wholesale_Orders` | `order_id`, `customer_id`, `received_at`, `raw_order_text`, `translated_order_text`, `parsed_items`, `classification`, `agent_reason`, `status` |

`usual_pattern` is text containing the recorded ordering pattern. `in_stock` is treated as a boolean. `received_at` is mapped as a date/time; `parsed_items` is stored as text. The order classification/status fields must accept the values shown above. The original form field labels are `Kunden Email` and `Bestelltext`; expressions depend on those labels. This is a mapping reference, not a complete Airtable base export.

## Limits and next improvements

- A valid product ID does not prove that the language-to-product match is semantically correct.
- Quantity comparison recognises limited free-text patterns with explicit kilogram amounts. It is not a general order-history model.
- Urgency keywords and LLM interpretation can misread delivery dates or event context.
- Parser output does not have complete schema validation. Failures before the routing fallback are not covered by a central error notification.
- No duplicate-order detection, automatic customer creation, stock deduction, payment processing or roasting planning.

Before a real deployment, next steps would include complete parser validation, central error handling, structured customer patterns, duplicate detection and broader evaluation. These improvements are not implemented here.

## Publication scope

Credential references, cached resource URLs/names, deployment metadata and original Airtable/Slack identifiers were removed or replaced. Prompts, code, node versions and graph connections were retained. No private server URL, live form link, public Airtable share, course PDF or customer input dataset is included.

The original course submission is kept separately. This repository presents my learning implementation and its documented limits; it does not claim ownership of the course scenario or third-party tools.
