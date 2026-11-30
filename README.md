# Overture Data Provider Toolkit

This is the development repository for a self-service toolkit for smaller Overture Places data providers. The toolkit will help providers profile, map, normalize, and validate their data locally, then prepare and submit a payload and manifest. It covers full Places drops, business-owner-verified data, and Places Connect verification events.

The provider interface will be a CLI and a plugin that bundles agent skills. Codex and Claude are the first plugin targets and will be developed together. The CLI and both plugins will use the same tools, with an open protocol interface so other agents can also call them. The toolkit delivers the package to S3. Overture’s GitHub automation starts downstream processing after submission.

Start with the [draft requirements](docs/requirements.md) and the [prototype decisions and open questions](docs/prototype.md).

| Path | Purpose |
| --- | --- |
| `docs/` | Requirements, design decisions, and provider and developer documentation |
| `src/overture_data_provider_toolkit/` | Python CLI and toolkit implementation. The `tools/` subpackage is for operations shared by the CLI and skills. |
| `schemas/` | Toolkit-owned contracts, including submission manifests and validation results |
| `skills/` | Shared instructions for agents using the toolkit |
| `plugins/` | Packaging for each supported agent client |
| `examples/` | Synthetic provider examples for documentation and walkthroughs |
| `tests/` | Automated tests and synthetic fixtures |

Use synthetic data for checked-in examples and fixtures. Keep real provider drops, generated submissions, and credentials in the approved storage for the pilot.
