---
name: upsola-data-validation
description: Validate imported, external and generated financial datasets used by Upsola, especially bond/ESMA catalogues, identifiers, dates and provenance.
---

# Upsola Data Validation

## Data provenance

- Record where data came from, when it was retrieved, the transformation applied, and any known limitations.
- Keep source facts separate from derived fields and user-entered values.
- Preserve original source values when normalization is needed, where practical.
- Never invent a value to fill a missing field. Use an explicit unknown/null state and explain it in the UI when material.
- Do not describe a dataset as complete, real-time, verified, or authoritative unless the source and validation support that claim.

## Bond and ESMA catalogue rules

- An ISIN is an identifier, not proof of a current quote, an active listing, a complete bond record, or an enriched instrument profile.
- Treat the ESMA catalogue as a discovery/input source according to its documented scope. Do not infer missing coupon, maturity, currency, price, yield, issuer, or payment schedule.
- Keep missing maturity dates genuinely missing. Never substitute a placeholder date that could be mistaken for a real maturity.
- Distinguish invalid source data, absent data, parsing failures, and values that are not applicable.
- Validate ISIN format and uniqueness, but do not treat format validation as proof that an identifier is valid or currently active at the issuer/market.
- Parse dates strictly and preserve the source timezone/precision where provided. Reject ambiguous or impossible dates rather than silently coercing them.
- Validate numeric ranges, decimal separators, currency codes, and units before calculations.
- When splitting large catalogues into parts, verify record counts, stable ordering or deterministic partitioning, file sizes, checksums, and manifest consistency.

## Import and transformation safety

- Make imports repeatable where possible; rerunning a job should not create duplicate instruments or transactions.
- Define stable keys and duplicate-resolution rules explicitly.
- Preserve rejected rows and actionable error reasons in an audit output rather than silently dropping them.
- Do not silently convert malformed values to zero.
- Keep source snapshots or reproducible fixtures for regression tests when licensing and repository size permit.

## Tests and reporting

Test valid, invalid, missing, duplicate, boundary, and malformed records. Include cases with absent maturity dates, unknown currencies, malformed identifiers, decimal separators, and inconsistent manifest metadata when relevant.

Report:
- source and retrieval date;
- number of records read, accepted, rejected and deduplicated;
- validation rules applied;
- missing fields and known limitations;
- whether checksums and manifest counts matched.

Never claim that a catalogue row is a fully verified bond record unless every required field has been independently validated.
