# Overture Data Provider Toolkit

The Overture Data Provider Toolkit is a set of Overture-maintained tools and agent skills for self-service Places submissions. Smaller data providers can prepare full Places drops or scheduled business-owner-verified Places Connect updates, check data quality and verify schema and license conformance, and deliver the payload and manifest to Overture.

Providers use the toolkit through an agent plugin or a command-line interface (CLI). The toolkit prepares and validates submissions on the provider side and delivers them to a provider-scoped S3 location. Overture owns downstream intake, exception review, and publication decisions.

## Repository layout

| Path | Purpose |
| --- | --- |
| [`tools/`](tools/) | Operations for data preparation, validation, submission, and status |
| [`skills/`](skills/) | Shared agent workflows that guide providers through those operations |
| [`plugins/`](plugins/) | Packaging for agent clients, including Claude and Codex |
| [`docs/`](docs/) | Requirements, design decisions, and guides for providers and contributors |
