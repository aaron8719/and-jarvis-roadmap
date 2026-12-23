# AnD JARVIS · Public roadmap

**Sales automation for commercial energy teams**  
[First proposal](#first-proposal) · [Roadmap](#roadmap) · [Give feedback](#give-feedback)

AnD Agency is developing JARVIS alongside its CRM and partner portal. A recurring problem in energy sales is that one company may operate several sites, receive a single offer covering all of them, and have different supply contracts at each site. A spreadsheet import can easily merge the wrong records or trigger duplicate follow-ups.

This repository documents how we plan to address that problem and which parts might be useful to other teams. **The application code is private.** The public material currently consists of this roadmap, a proposed import format and synthetic test cases. No software package has been released here.

## First proposal

### Import companies and sites without losing their relationships

Consider the following fictional CSV. The unit for annual consumption is kilowatt-hours. A blank value means the consumption is unknown.

```csv
company_id,site_id,service,annual_kwh
demo-01,north,electricity,120000
demo-01,north,gas,80000
demo-01,south,electricity,
demo-01,north,electricity,120000
```

A first importer should produce **one company, two sites and three service records**. The fourth row is an exact duplicate. North has two distinct services. South is missing a consumption figure, so the importer must preserve that uncertainty.

| Test | Expected behavior |
| --- | --- |
| Import the same file twice | The second run creates no new records or follow-up tasks. |
| Change the last row to 125000 kWh | Flag conflicting values for review and show both source rows. |
| Enter zero for South | Preserve the reported zero as distinct from a missing value. |
| Add another company with a site called north | Keep both companies and their sites separate. |

The proposed key is `company_id + site_id + service` within one data source. It assumes one service record of each type per site. A site with several electricity meters is a useful counterexample. We want to test whether a separate meter identifier should be required in that case.

## Roadmap

These are proposals for future public work. Their order reflects current priorities. Release dates and licenses remain undecided.

| Priority | Area | Proposed public deliverable | What it should demonstrate |
| --- | --- | --- | --- |
| 1 | CRM data quality | CSV schema, validation rules and synthetic fixtures | Repeated imports preserve company and site relationships. |
| 2 | Sales workflows | Reference workflow for calls, meetings and follow-ups | A rescheduled meeting replaces the original reminder. A contact opt-out stops outreach. |
| 3 | Solar assessment | Example data model for commercial rooftops | Separate observed, unknown and verified rooftop information. Preserve source and review date. |
| 4 | Offers and partner handoffs | Examples for electricity, gas and solar contracting | One proposal can cover multiple sites. Submission, acceptance and settlement remain separate events. |
| 5 | Integrations | Provider-neutral examples for CRM, calendar and telephony events | Retrying the same event does not create a duplicate task. |

## How we plan to build and test

- Use Claude Code to review proposed interfaces, turn edge cases into regression tests and draft integration examples.
- Keep data sources and human review decisions visible when automating record matching or solar assessment.
- Before publishing a component, review its dependencies and license, document its limitations and provide a reproducible example with synthetic data.

## Give feedback

Open a GitHub issue with a small fictional example, the result you expect and the failure you want to prevent. We are especially interested in cases involving multiple meters, mixed energy services or one offer covering several locations.

Please keep customer information, real contracts, credentials and internal system details out of public issues.
