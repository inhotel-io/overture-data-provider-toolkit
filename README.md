# Overture Data Provider Toolkit

The Overture Data Provider Toolkit is a proposal for self-service Places submissions. It helps smaller data providers prepare a full Places drop or scheduled business-owner-verified Places Connect updates, check schema, quality, and license conformance, and deliver the payload and manifest to Overture.

Providers use shared toolkit tools through an agent plugin or CLI. The toolkit prepares and validates submissions on the provider side and delivers them to a provider-scoped S3 location. Overture owns downstream intake, exception review, and publication decisions.

## Repository layout

| Path | Purpose |
| --- | --- |
| [`tools/`](tools/) | Operations for data preparation, validation, submission, and status |
| [`skills/`](skills/) | Shared agent workflows that guide providers through those operations |
| [`plugins/`](plugins/) | Packaging for supported agent clients, starting with Claude and Codex |
| [`docs/`](docs/) | Requirements, design decisions, and guides for providers and contributors |

The [30 November 2026 concept presentation](docs/presentations/20261130%20-%20Overture%20Data%20Provider%20Toolkit%20Concept/) includes editable Slidev source and a browser-ready snapshot. The [sharing proposal](docs/presentation.md) describes how to give reviewers a hosted playback link.
