# Overture Data Provider Toolkit — Draft Requirements

## Executive Summary

Overture seeks a programmatic way for its smaller data providers to deliver Places data, but in a scalable, self-service way. Data providers may send two kinds of data:
1. Full places data drops
2. Business-owner-verified data as defined in detail in the Places Connect proposal


## The Problem

Smaller data providers currently lack a straightforward way to prepare and submit places data and verification metadata to Overture. Overture doesn't provide clear, comprehensive guidance. As a result, providers send data to Overture in any format, at any cadence.

Overture has a small team. Every non-standardized data drop requires non-trivial effort to map the provider's schema to Overture's, validate data integrity and build a custom mechanism for extraction and ingestion into Overture's data corpus.

The manual data drop quality review process is suboptimal for several reasons:
- It delays the estimation of the volume of new place additions.
- Integrity issues are discovered with a delay.
- No immediate feedback for the data provider.
- Critical dependency on a single data analyst.
- The current process doesn't scale. With 100+ data providers, the current inefficiencies would compound to unsustainable levels.

## The Solution

We standardize data intake and make it self-service for data providers.

Provider onboarding ensures that an S3 bucket is identified for data drops of all data providers. Each provider receives a token allowing them to 'sign' their data drops.

Before submission to Overture, data providers ensure:
- Normalization to Overture's schema (with embedded guidance from Overture on resolving common mapping challenges and empowering the provider to ensure schema conformance)
- Data quality checks and validation (with embedded guidance from Overture on handling common quality validation errors)
- License conformance is verified, ensuring that only explicitly licensed data is included in a transfer package.
- Generation of metadata with analytics saved in a manifest file.

The submission process is also standardized:
- Common S3 bucket location, but compartmentalized to guarantee provider isolation.
- Standard filenames with timestamps, provider identification, dataset identification and drop version information.
- Normalized schema for data Overture expects, plus a custom provider-defined schema and documentation for all other data included in the drop.
- Metadata carries a per-provider token to ensure authenticity (to prevent provider A from sending data while pretending to be provider B).

Data providers interact with Overture's intake process through their favorite AI agent client tool. This is possible because all tools a data provider needs to convert their bespoke datasets and submit them to Overture in the expected format are included in a freely downloadable "Overture Data Provider Toolkit". This is a CLI-based set of scripts packaged as a Claude/Codex/Gemini module comprising relevant tools and agent skills.
Included are:
- get_overture_places_schema (Pydantic model)
- get_overture_places_schema_normalization_guidelines
- check_overture_places_schema_conformance
- check_places_license_conformance
- build_transformation_to_overture_places_format
- transform_to_overture_places_format
- get_overture_queue_status
- etc. (generate statistics, generate_manifest, submit_places_to_overture, patch_places_at_overture, ...)

Tools include variants for complete data drops, business-owner-verified data drops and business-owner-verification events, a.k.a. Places Connect.

Tools included in the toolkit provide instantaneous feedback to the data provider's agent, allowing it to reason over any issues and correct them directly on the provider's client side.

A lightweight GUI over the default CLI is optional and we may consider it as we scale to less tech-savvy organizations.

Overture receives submitted places data drops (a data file with a payload and a manifest) in S3.

The Overture team will configure automation (such as GitHub actions) that will trigger upon each successful submission. (Outside of the scope of the Data Provider Toolkit.)

## Approach

Jan will draft the requirements for Overture review and prototype the workflow in a personal repository to simplify access and coordination during development. The prototype will use InHotel Places data as input and produce data normalized to the Overture Places schema. Once the workflow is functional, the plan is to move the code to an Overture repository for Eric’s engineering team and Warren to integrate, improve, and deploy. Nätvaro and MapsExperts would then be invited to try it.

Following Albi’s discussion with Amy, the agreed prototype direction is a GitHub-based workflow that fits Overture’s existing processes, with no new frontend. Jan will evaluate Dev Seed’s existing profiling and schema mapping tools for reuse. The Data Provider Toolkit is a bundle of tools for preparing, validating, and submitting listing data. Its provider-facing interface is a set of agent skills packaged in a plugin. GitHub runs the submission workflow, and the prototype will validate how the plugin hands off submissions and returns feedback.

## User stories

- As a **data provider**, I want to submit a full data drop and provide the required Places Connect metadata through a self-service workflow, so that I can provide the same inputs Overture receives from larger members.
- As a **data provider**, I want to see my total POI count, counts by category, and available attributes, so that I can understand what I’m submitting and spot gaps early.
- As a **data provider**, I want to review and correct suggested mappings from my source fields to the Overture Places schema, so that I can prepare a conformant feed without starting the mapping from scratch.
- As a **data provider**, I want to normalize and validate my data before submitting it, so that I can resolve schema issues myself.
- As a **data provider using an agent**, I want to install the toolkit plugin and use its skills to prepare and submit my data in one or two prompts, so that I can repeat the process with minimal effort.
- As a **data provider**, I want a sandbox submission option and a preliminary license check, so that I can identify intake and licensing issues before formal review.
- As an **Overture data reviewer**, I want to receive a normalized feed, its Places Connect metadata, and a consistent dataset profile, so that I can assess a submission with less manual preparation.
- As an **Overture engineer**, I want a documented workflow that fits Overture’s GitHub setup, so that my team can integrate, deploy, and maintain it after handover.

## Business requirements

1. **Equivalent intake for providers.** The prototype should deliver a full listing data drop and capture the Places Connect metadata that Overture needs from providers.
2. **Provider responsibility for conformance.** Providers should review suggested mappings, resolve validation errors, and submit data that conforms to the Overture Places schema. The toolkit should make those steps easy to complete.
3. **Consistent evidence for review.** Overture reviewers should receive the dataset profile and structured validation results alongside the feed and metadata. Preliminary license checks can surface issues for review. Overture retains authority over formal license acceptance and publication.
4. **Pilot and handover.** Demonstrate the workflow with InHotel data, move the functional prototype into an Overture repository for integration, and then invite Nätvaro and MapsExperts to try it. Coordinate the broader provider model and onboarding materials with Elliot and the Overture team.
5. **Provider interface.** Package the toolkit’s agent skills together in a plugin that providers can use to prepare, validate, and submit a feed with its Places Connect metadata.

## Technical requirements and constraints

### GitHub workflow

- Prototype the submission workflow on GitHub using Overture’s existing processes where possible. The prototype should require no new frontend.
- Validate whether GitHub Actions and the GitHub capabilities available to Overture can support the provider interactions that make the workflow self-service, especially reviewing and confirming mappings, correcting errors, submitting data, and receiving feedback. Consult John or another Overture GitHub expert about available tools and subscriptions.
- Keep any sandbox submissions separate from published data. The stand-up identified S3 access as a dependency to confirm. Overture still needs to define the storage, access, and retention model.

### Feed, metadata, and baseline validation

- Use InHotel Places data as the prototype input and produce a full drop normalized to the Overture Places schema. Capture the Places Connect metadata required for the submission. Confirm the required fields and how Overture expects to receive them, including whether they belong in the submission manifest.
- Include basic dataset profiling as a baseline. Report the total POI count, POI counts by category, and the attributes present. Review Dev Seed’s existing specs and code before building equivalent tooling.
- Evaluate Dev Seed’s tooling for automatically suggesting a mapping to the Overture Places schema. Let providers review, correct, and confirm the mapping before relying on it for normalization and submission.
- Use the applicable Overture Pydantic models for schema validation. Return actionable schema errors so providers can correct and revalidate their data. Identify the schema version used in validation results and submission metadata.
- Generate a machine-readable submission manifest as proposed in the stand-up. Agree with Overture on its fields, format, and versioning.

### Agent skills and plugin packaging

- Bundle the provider-facing skills in a Data Provider Toolkit plugin. The skills should guide providers through profiling, mapping review, normalization, validation against the Overture Pydantic models, and submission of the feed with its Places Connect metadata. Aim for one or two prompts for the submission flow.
- Connect the plugin to the GitHub submission workflow so providers can submit data and receive validation results or actionable feedback through the skills. Confirm which agent clients to support first, including Claude and Codex, and how the handoff works.
- The stand-up also proposed preliminary license checks and sandbox submission through the plugin. Confirm whether both belong in the initial prototype. Python and npm distribution remain options for reusable components.
- **Stretch goal.** Automate the quality checks Warren typically performs, potentially as individual agent skills. Return an intake acceptance result or actionable feedback explaining what to fix. Define with Overture which checks can be automated and where a reviewer still needs to make a decision. Formal license and publication decisions remain with Overture.

### Handover and planning estimates

- Jan will prototype in a personal repository. Once it is functional, move the code and workflow documentation into an Overture repository for Eric’s engineering team and Warren to integrate, improve, and deploy.
- Jan estimated **1–2 person-weeks total** for one-time Overture integration, split roughly evenly between Warren and engineering, and **up to 1 person-day per month** for steady-state upkeep.
- The stand-up separately estimated **1–2 months of engineering work** for the intake development project. Confirm both estimates once the prototype scope, reuse opportunities, and handover responsibilities are clearer.

## Open questions for Overture review

1. What feed formats, schema version, and Places Connect metadata fields should the prototype support? What belongs in the manifest, and how should the feed and metadata be delivered together?
2. Which Dev Seed profiling and mapping components are available for reuse? What gaps would the prototype need to fill?
3. Which agent clients should the plugin support first? Which GitHub features can it use for provider access, submission, and feedback, and what interactions need a proof of concept?
4. Which checks should block submission, which should provide feedback, and which of Warren’s checks should be prioritized if the stretch goal proceeds? What does automated intake acceptance authorize?
5. What should a preliminary license check cover, and how should the workflow route a submission for formal review?
6. Where should sandbox submissions and validation results be stored? Who can access them, and how long should they be retained?
7. How should subsequent full drops replace earlier ones? When would incremental or streaming updates be needed?
8. What will count as a successful InHotel pilot and a successful trial with Nätvaro and MapsExperts? Potential measures include provider completion, mapping corrections required, and manual review time.
9. Which Overture repository and team will own deployment, support, and maintenance after handover?
10. Do the opening hours and A2A agent linking extensions discussed in the stand-up have intake requirements for this toolkit, or should they be scoped separately?
