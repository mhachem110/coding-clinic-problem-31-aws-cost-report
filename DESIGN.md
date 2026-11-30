# Design: Weekly AWS Cost Report

## Problem

Cloud spending appears across many services and ownership tags. Reviewing raw billing data takes time and makes large cost drivers easy to miss. The challenge is to produce a weekly executive report that ranks costs by service and by tag.

## Goal

Read a daily AWS Cost Explorer response grouped by `SERVICE` and one `TAG` key, then generate a compact Markdown report with the reporting dates, total cost, estimated-day count, highest-cost services, and highest-cost tag values.

## Conceptual solution

The AWS CLI fetches the data and handles authentication. The Python script stays offline: it reads the saved JSON, aggregates its grouped rows, and writes the report. This keeps the calculation easy to demonstrate with synthetic data and avoids placing cloud credentials in the program.

## Architecture

```mermaid
flowchart LR
    AWS[AWS Cost Explorer] -->|daily GetCostAndUsage response| JSON[Local JSON file]
    JSON --> Parse[Read and validate groups]
    Parse --> Sum[Aggregate with Decimal]
    Sum --> ServiceRank[Rank service totals]
    Sum --> TagRank[Rank selected tag values]
    ServiceRank --> Report[Markdown executive report]
    TagRank --> Report
    Sum --> Report
```

## Data flow

1. Request `UnblendedCost` at daily granularity, grouped by `SERVICE` and a tag such as `Environment`.
2. Save the AWS response as JSON.
3. For each daily group, add the amount to the total, that service's total, and that tag value's total.
4. Sort both rankings from largest to smallest.
5. Write a Markdown report with the date range, currency, total, rankings, and count of estimated days.

AWS encodes a tag group as `TagKey$TagValue`. An empty suffix is shown as `(untagged)`. The Cost Explorer end date is exclusive, so the report displays the last included day.

## Code responsibilities

The Python source is deliberately not part of this showcase repository. Its responsibilities are:

- `analyze`: validate the response structure, use `Decimal` for money, and build total/service/tag aggregates.
- `ranking_table`: sort a ranking and format its rows as a Markdown table.
- `build_report`: assemble the date range, total, estimated-day count, and rankings.
- `main`: read the input file and command-line options, write the report, and return a nonzero status for invalid input.

## Report design

The report is meant to be scanned quickly: the total and period appear first, followed by separate tables for service spend and tag-value spend. Costs retain the currency returned by AWS. Estimated periods are called out so recent or provisional data is visible.

The synthetic example represents November 23 through November 29, 2026. It totals `199.65 USD`: EC2 `141.10 USD`, RDS `43.50 USD`, and S3 `15.05 USD`. By tag, `prod` totals `183.60 USD`, `dev` `15.05 USD`, and `(untagged)` `1.00 USD`.

## Safety and limits

- The input and output are local files; the program does not write to AWS.
- Real billing exports can expose account, service, and team spend. Keep them private.
- The report uses `UnblendedCost` and one tag key. Azure Cost Management input would need its own adapter.
- Cost allocation tags must be activated in AWS. Untagged costs remain visible as `(untagged)` rather than being silently dropped.
- The sample report uses synthetic costs and is not a statement of actual cloud spend.
