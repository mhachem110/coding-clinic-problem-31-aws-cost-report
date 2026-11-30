# Weekly AWS Cost Report

A small showcase for Cloud & DevOps Coding Challenge #31: turn AWS Cost Explorer data into a clear weekly summary of the largest cloud cost drivers.

## The problem

Cloud bills are difficult to scan when costs are split across many services and teams. A manager needs a short report that answers two questions: **which services cost the most, and which tagged environments account for the most spend?**

## The solution

Fetch daily costs from AWS Cost Explorer grouped by service and one cost-allocation tag. A Python program reads the returned JSON locally, adds up exact decimal amounts, ranks services and tag values, and creates a Markdown report.

This public showcase contains the design, synthetic sample input, and a sample report. The Python source is shared separately and is intentionally not included here.

## Sample result

The included synthetic week totals **199.65 USD**. EC2 is the largest service at **141.10 USD**. The `prod` tag value accounts for **183.60 USD**. One of the seven days is marked as estimated.

- [Design and architecture](DESIGN.md)
- [Sample Cost Explorer response](examples/cost-response.json)
- [Sample Markdown report](examples/sample-report.md)

## How to collect AWS data

AWS Cost Explorer's `GetCostAndUsage` operation can group data by `SERVICE` and a tag in one request. The start date is inclusive and the end date is exclusive. Cost-allocation tags must be activated before they appear in Cost Explorer.

- [GetCostAndUsage API](https://docs.aws.amazon.com/aws-cost-management/latest/APIReference/API_GetCostAndUsage.html)
- [AWS cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)

The implementation reads a local JSON file. It does not need AWS credentials and does not make cloud changes.
