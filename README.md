# HMRC Digital Platform Reporting XML starter

Plain-English starter files for UK digital platform operators who must report sellers to HMRC.

**Publisher:** Harmony Compliance  
**Contact:** [hello@harmonycompliance.co.uk](mailto:hello@harmonycompliance.co.uk)

> Reference starter templates only — not regulated legal or tax advice.

This repository is a **sample pack**. It does **not** contain the PlatformXML engine.

## What this reporting rule is, in everyday words

If you run a UK digital platform that connects sellers with customers, and you know what sellers are paid, HMRC may require you to collect seller details and send HMRC a yearly report.

The report is an **XML file**. XML is a structured text file. HMRC’s format follows the OECD DPI schema, version 1.0.

The legal basis is the Platform Operators (Due Diligence and Reporting Requirements) Regulations 2023 ([SI 2023/817](https://www.legislation.gov.uk/uksi/2023/817)).

## The 31 January deadline

You must submit the report, without errors, by **11:59pm on 31 January** for the previous calendar year.

So the report for **1 January 2026 to 31 December 2026** is due by **11:59pm on 31 January 2027**.

You must also give each reported seller a copy of their reported information by that same deadline.

Official guide: [Submit your digital platform report](https://www.gov.uk/guidance/manage-your-digital-platform-reporting)

## Small sellers of goods: the SI 2023/817 exception

You do **not** need to report a seller who, in the year:

- made **fewer than 30 sales of goods**, **and**
- was paid **€2,000 or less** in total for those goods.

**Both** conditions must be true.

This exception is for **sales of goods** only. It does **not** apply to services, rental of transport, or rental of property.

Official guide: [Check if you need to register as a digital platform operator](https://www.gov.uk/guidance/check-if-you-need-to-register-as-a-digital-platform-operator)  
HMRC manual: [IEIM901630 — Excluded Sellers](https://www.gov.uk/hmrc-internal-manuals/international-exchange-of-information/ieim901630)

## Common XML mistakes HMRC calls out

HMRC says the XML file must:

- show the information as **quarterly** figures
- use **whole numbers** for money, for example £20, not £20.30
- match the schema and business rules
- put the **platform operator ID** in `SendingEntityIN`, **not** the registration ID
- have **all comments removed**

The file must not be bigger than 100MB, and must not be a zip file.

Official guide: [Create a digital platform report](https://www.gov.uk/guidance/create-a-digital-platform-report)

A spreadsheet can still contain pounds and pence. The XML you submit is the file that must use whole numbers.

## What’s in this repo

| File | What it is |
| --- | --- |
| `README.md` | This plain-English guide |
| `sample-sellers.csv` | A fictional seller spreadsheet in the same columns PlatformXML expects |
| `mcp-config.example.json` | Ready-to-paste settings so Claude Desktop or Cursor can talk to the free PlatformXML checker |
| `LICENSE` | MIT licence |

## Sample CSV columns

```
seller_id,seller_type,res_country,tin,tin_issued_by,first_name,last_name,entity_name,birth_date,address_country,address_free,activity_type,currency,cons_q1,cons_q2,cons_q3,cons_q4,fees_q1,fees_q2,fees_q3,fees_q4,tax_q1,tax_q2,tax_q3,tax_q4,num_q1,num_q2,num_q3,num_q4,vat,bank_identifier,account_holder_name
```

In plain English:

- `seller_type` is `Individual` or `Entity`
- `activity_type` is `SaleOfGoods`, `PersonalServices`, or `ImmovableProperty`
- `cons_q1` to `cons_q4` are the amounts paid to the seller in each quarter
- `num_q1` to `num_q4` are the number of sales or activities in each quarter

The rows in `sample-sellers.csv` are **fictional examples**, including fictional names, addresses, and tax numbers. They match the sample used by the PlatformXML “Load realistic UK sample” button. Replace them with your own seller records before you rely on any result.

You can also download the blank column template from [PlatformXML](https://platform.harmonycompliance.co.uk/template.csv).

## Try it in one click

1. Open [PlatformXML](https://platform.harmonycompliance.co.uk/).
2. Click **Load realistic UK sample**, or upload `sample-sellers.csv` from this repo.
3. Check the sellers and generate the XML in your browser.

The checker runs in your browser. Seller details are not uploaded to our servers.

## Connect an AI assistant (optional)

MCP is a standard way for an AI assistant, such as Claude Desktop or Cursor, to call a tool.

Free MCP endpoint:

`https://platform.harmonycompliance.co.uk/mcp`

Copy the matching block from [`mcp-config.example.json`](mcp-config.example.json).

- **Cursor:** put the `cursor` block into `.cursor/mcp.json`.
- **Claude Desktop:** put the `claude_desktop` block into `claude_desktop_config.json`. Claude Desktop uses a small local helper called `mcp-remote`, started with `npx`.

More install notes: [PlatformXML install page](https://platform.harmonycompliance.co.uk/install)

## Licence and notice

MIT License. See [LICENSE](LICENSE).

Reference starter templates only — not regulated legal or tax advice.

GOV.UK content is available under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
