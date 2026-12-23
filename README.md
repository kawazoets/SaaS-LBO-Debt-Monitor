# SaaS LBO Debt Monitor

An independent research project examining refinancing and credit risk in SaaS companies acquired through leveraged buyouts, particularly in the early 2020s.

## Research question

How might AI-driven changes to recurring SaaS revenue affect the value, refinancing prospects and eventual recovery of existing LBO debt?

The first case study will be Zendesk, inspired by Citrini Research's hypothetical scenario. The scenario is a research prompt, not evidence of an actual default.

## Data

- [Companies](data/companies.csv): acquisition dates, sponsors and transaction values.
- [Debt facilities](data/debt_facilities.csv): borrower, facility amounts, interest terms, maturities, covenants and disclosed creditors.
- [Credit observations](data/credit_observations.csv): dated debt valuations, refinancing events, operating metrics and other material developments.

## Method

- Prioritize original acquisition announcements, regulatory filings, lender disclosures and rating reports.
- Keep actual data separate from forecasts and hypothetical scenarios.
- Identify the date, source URL and unit of each observation.
- Distinguish transaction value from debt raised; distinguish fair value from quoted market price.
- Leave undisclosed or unverified values blank, rather than treating them as zero.
- Trace disclosed creditors and funding sources wherever possible.
- Assess potential distressed-debt buyers only when supported by evidence.

## Status

Initial Zendesk research was recorded on 23 December 2026. Read the [Zendesk case study](research/zendesk.md) for findings and limitations. No automated monitoring is enabled.
