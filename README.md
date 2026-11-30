# Microsoft SQL Server: update a row status and download the record

The [Microsoft SQL Server integration](https://noca.ai/integrations/sql-server/) connects Noca to Microsoft SQL Server rows. This demo is a public page that resembles the product, using mock data. It does not sign in to a live account.

## What the demo does

The page is laid out like the product and filled with mock records for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Changing a status downloads an updated record.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  list[Microsoft SQL Server row list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change one status and download the record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=sql-server-demo).

## The exact prompt

```text
Create a public page that looks like a SQL Server results grid for table vendor_intake. Show columns company, status, and owner, with three rows for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Changing a status downloads the row. Do not connect a live SQL Server database. No login.
```

## How it works

The prompt asks for the row list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Microsoft SQL Server API. A real Microsoft SQL Server connection can replace the records after the page works. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the row page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live Microsoft SQL Server account?

No. It uses three fictional rows so the demo does not need a paid Microsoft SQL Server account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated row record. A dialog with only Done is not enough for this demo.

### Can I run Microsoft SQL Server actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Microsoft SQL Server connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Microsoft SQL Server token into this repo.

### Why is there no Microsoft SQL Server API script?

A local script would not show the Noca Microsoft SQL Server integration. The published page is the demo. A live account can replace the sample rows later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Microsoft SQL Server rows and statuses, using fictional data.

## Related Noca products

- [Microsoft SQL Server Integration](https://noca.ai/integrations/sql-server/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
