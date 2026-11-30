# Prototype decisions and open questions

The [draft requirements](requirements.md) describe a provider-side workflow for preparing data before Overture receives it. Providers review suggested schema mappings and confirm that their normalized feed conforms to the target schema. The toolkit should report POI counts overall and by category, list available attributes, return actionable validation errors, and produce a machine-readable manifest. Evaluate Dev Seed’s existing work for reuse in profiling and mapping.

Use InHotel Places as the first pilot source. The expected output is a normalized full drop and the agreed Places Connect metadata. The design also covers business-owner-verified drops and verification events. Confirm the prototype coverage for each with Overture. Use the applicable Overture Pydantic models for Places schema validation and identify the version used in validation and submission outputs.

## Confirmed for the prototype

- **Submission boundary.** The toolkit delivers the payload and manifest to S3. After a successful submission, Overture’s GitHub automation starts downstream processing. See the open questions for access and status.
- **Agent clients.** Develop Codex and Claude packaging together around shared skills and toolkit operations. Make those operations available through an open protocol so other agents can call them. The protocol and operation contracts still need to be selected.

Formal license approval and publication remain with Overture. The requirements distinguish preliminary license checks from formal review. Automating Warren’s full quality review is a stretch goal.

## Decisions to confirm

- **S3 access and downstream status.** Confirm the access model for provider-isolated S3 storage, where the provider’s identity is verified, what signals a successful delivery, and where the toolkit reads downstream status.
- **Pilot contracts.** Confirm the incoming InHotel feed format, target Places schema version, and reference specifications for Places Connect metadata and verification events. Confirm the required manifest fields and how dataset identity and drop version are represented.
- **Open protocol interface.** Select the protocol and the operation contracts that independent agent clients will use.
- **Pilot coverage.** Confirm whether the first end-to-end path covers full drops with Places Connect metadata only, or also covers standalone verified data, verification events, status, and targeted corrections.
- **Validation and reuse.** Identify the Dev Seed components available for reuse. Agree which schema, quality, and license checks block submission and which return advisory feedback.

The repository layout uses Python for the CLI and tools because the draft calls for Pydantic validation. The shared skill sources and client-specific packaging have separate homes so Codex and Claude can share the same toolkit logic.
