---
name: product-metrics
description: "A product's key metrics in Notion: define the metric set once, then record each due reading on a scheduled run. Load when a run asks to collect product metrics, when a product has no metric page, and before judging a product's state against its goal or a roadmap milestone."
---

# Product metrics

Purpose: one place per product where the stakeholder sees, with dates, whether the product moves toward its goal. The product owner owns it (→ RP-108).

**Where it lives.** Each product has one Notion page `<Product>: metrics`, under the same parent as the product's roadmap page and linked from that roadmap page. The metrics page holds the definitions table and the readings database. No link on the roadmap page means the product has no metric set: run **Define**.

## Define (once, or when the stakeholder changes the goal)

1. Read the inputs: the stakeholder's goals page, the product's roadmap page (decisions, milestones), the success-metrics section of the product's first spec, and the target project's measurement log.
2. Choose three to seven key metrics. Each one answers one question a goal or a milestone asks, and leading indicators stand in until revenue exists. Prefer a metric already defined and measured; a new one needs a source that exists today.
3. Write the definitions table at the top of the metrics page, one row per metric:

   | Field | Content |
   |---|---|
   | Metric | Short name, used verbatim as the readings `Metric` value |
   | Question | What it tells the stakeholder |
   | Source | The exact tool call with every filter, or the exact command; UTC |
   | Window | The period one reading covers, e.g. last 30 days |
   | Cadence | How often a reading is due, e.g. weekly or monthly |
   | Target | The number or milestone it is judged against, with the milestone date |

   Two analytics endpoints can count the same thing differently, so the source names one tool and one filter set, and every reading uses exactly that.
4. Create the readings database inside the metrics page: one row per metric per window. Properties: `Metric` (select), `Period` (date range), `Value` (number), `Numerator` and `Denominator` (numbers, when the metric is a ratio), `Status` (select: `ok`, `no source`, `error`), `Note` (text).
5. Add one line to the roadmap page: `Metrics: <link to the metrics page>`.
6. Take the first reading of every metric with **Collect**.
7. Report to the stakeholder: the metrics with source, cadence and target, the first readings, and each metric that has no source yet.

Done when every metric has a definitions row, a first readings row (a value or a status), and the roadmap page links the metrics page.

## Collect (each scheduled run)

1. Open the metrics page from the roadmap link and read the definitions table.
2. Query the readings database. A metric is **due** when the end of its latest `Period` is older than its cadence. A metric and window that already has a row gets no second row, so a repeated run writes nothing new and a skipped run catches up.
3. For each due metric, read the value with exactly the defined source and window.
4. Write one row per due metric. A source that is unreachable or fails gets a row with `Status` `no source` or `error` and the error in `Note`; the value stays empty. The product owner records the gap and leaves building the source to delivery.
5. Compare each new value with its target and its previous reading.
6. Report in the stakeholder's language, at most eight lines: values that changed, any metric past a milestone threshold (with the change it triggers on the roadmap page, as a proposal), and each gap. With nothing due, report one line.

Done when every due metric has exactly one new row for its window.

## Boundaries

- The run reads analytics and code; it writes only the metrics page, its database, and the one link line on the roadmap page.
- A change to a metric's definition, source or target is a stakeholder decision, asked per `decision-protocol`; wording is decided and noted in `Note`.
- A threshold crossing is reported as a proposal. Roadmap order, backlog cards and specs stay unchanged in a metrics run.
