---
theme: default
title: Overture Data Provider Toolkit Stories
info: The proposal for self-service Places intake, illustrated by inHotel’s first drop
canvasWidth: 1280
aspectRatio: '16/9'
routerMode: hash
favicon: 'data:,'
fonts:
  provider: none
defaults:
  layout: default
  class: story
class: story brief-slide brief-cover
---

# Data Provider Toolkit

<p class="cover-byline">Jan Popovic · <time datetime="2026-11-30">30 November 2026</time></p>

<div class="brief-exec-grid">
  <div>
    <p class="brief-claim">Self-service Places submissions for smaller data providers</p>
    <p class="lede">The Data Provider Toolkit gives providers a standard way to prepare, check, and deliver data to Overture.</p>
    <div class="brief-inputs">
      <p class="label">What providers can send</p>
      <ul>
        <li>Full Places data drops</li>
        <li>Scheduled business-owner-verified Places Connect increments</li>
      </ul>
    </div>
  </div>
  <aside class="brief-feedback">
    <h2>What I’d like from this call</h2>
    <dl>
      <div><dt>Direction</dt><dd>Does this directionally make sense?</dd></div>
      <div><dt>Concerns</dt><dd>Which assumptions have I got wrong?</dd></div>
      <div><dt>Gaps to fill</dt><dd>Where could the toolkit do more?</dd></div>
      <div><dt>Contributors</dt><dd>Who should I work with on the specifics?</dd></div>
    </dl>
  </aside>
</div>

<!--
The proposal makes Places intake scalable and self-service for smaller providers. The inHotel story illustrates onboarding, setup, data preparation, and delivery. Ask the audience whether the direction makes sense, which assumptions are wrong, where the toolkit can do more, and who should help work through the specifics.
-->

---
class: story brief-slide
---

# Context

<p class="lede">Smaller providers lack clear guidance for preparing and submitting Places data.</p>

<div class="brief-grid">
  <article>
    <h2>Inconsistent submissions</h2>
    <p>Feeds and verification metadata arrive in different formats and on different schedules.</p>
  </article>
  <article>
    <h2>Custom work for each drop</h2>
    <p>Overture’s small team maps schemas, checks data integrity, and builds custom ingestion paths.</p>
  </article>
  <article>
    <h2>Delayed feedback</h2>
    <p>Quality issues and analytics surface late. Providers wait for feedback, and review depends on a human analyst.</p>
  </article>
</div>

<p class="brief-takeaway">This manual workload is unsustainable at scale.</p>

<!--
Providers currently have to work out formats and cadence without comprehensive guidance. Overture absorbs the effort at intake. Manual review delays estimates of new Places additions and the discovery of integrity issues, and providers get no immediate feedback.
-->

---
class: summit-divider
---

<div class="divider-heading">
  <p>Story 01</p>

# Data provider onboarding

</div>

<!--
Start with what Overture prepares before it hands off to inHotel.
-->

---
class: story opening
---

<p class="label">Story 01 · Data Provider Toolkit</p>

# Overture onboards inHotel

<p class="lede">Overture and inHotel have agreed on the Places data license. Overture now prepares inHotel’s intake environment.</p>

<div class="assumptions">
  <p class="label">What Overture prepares</p>
  <ul>
    <li>Assign inHotel a provider identity.</li>
    <li>Prepare the approved license record and S3 access.</li>
    <li>Prepare the technical handoff.</li>
  </ul>
</div>

<figure class="partnership">
  <div class="partner-art" role="img" aria-label="Full-body cartoons of Elliot on the left and Jan on the right shaking hands"></div>
  <figcaption>
    <div><strong>Elliot</strong><span>Overture Data Partnerships</span></div>
    <div><strong>Jan</strong><span>inHotel business contact</span></div>
  </figcaption>
</figure>

<div class="foot">
  <span>Story 01 · Overture onboarding</span>
</div>

<!--
Introduce Elliot, who handles Data Partnerships at Overture, and Jan, inHotel’s business contact. The two organizations have agreed on the license terms. We start where Overture turns those terms into something the toolkit can use.
-->

---

<p class="label">License record</p>

# The agreement becomes a license record

<p class="lede">Overture generates and hosts the approved <code>license-overture-inhotel.json</code> from the signed agreement.</p>

<div class="columns">
  <div>
    <p class="label">Overture licensing</p>
    <div class="prompt">
      <p>“We can point both sides to the same approved revision.”</p>
      <p>Overture hosts the canonical file. The toolkit retrieves the current approved revision.</p>
    </div>
  </div>
  <div>
    <p class="label">What the record contains</p>
    <div class="fact">
      <strong>Provider and agreement</strong>
      <span>Stable provider ID, agreement reference, effective dates, and revision.</span>
    </div>
    <div class="fact">
      <strong>Themes and attributes</strong>
      <span>The covered themes and attributes, plus any exceptions for individual records.</span>
    </div>
    <div class="fact">
      <strong>Permitted uses</strong>
      <span>What Overture may do with the contributed data under the agreement.</span>
    </div>
  </div>
</div>

<div class="foot">
  <span>Story 01 · Overture onboarding</span>
</div>

<!--
Show how a signed agreement becomes a machine-readable input. Overture generates the record and confirms the revision with inHotel. The canonical file identifies licensed themes and stable attribute IDs and can record overrides for individual records. The signed agreement governs. The workspace example is a draft fixture.
-->

---

<p class="label">Technical onboarding</p>

# Overture prepares the technical setup

<p class="lede">Overture provisions inHotel’s S3 destination, access permissions, and provider-specific technical and support documentation.</p>

<div class="columns">
  <div>
    <p class="label">Overture engineering operations</p>
    <div class="prompt">
      <p>“Here’s where to send data, how to test access, and where to get help.”</p>
      <p>The readiness check uses a dedicated test path outside ingestion.</p>
    </div>
  </div>
  <div>
    <p class="label">What Overture sets up</p>
    <div class="fact">
      <strong>Assigned S3 location</strong>
      <span>Separate paths for readiness checks and Places submissions.</span>
    </div>
    <div class="fact">
      <strong>Provider-scoped permissions</strong>
      <span>Read, write, and delete in the test path. Upload to the assigned intake path.</span>
    </div>
    <div class="fact">
      <strong>Technical and support documentation</strong>
      <span>Publish inHotel’s delivery instructions and escalation route through Overture’s documentation.</span>
    </div>
  </div>
</div>

<div class="foot">
  <span>Story 01 · Overture onboarding</span>
</div>

<!--
Overture provisions an isolated destination in S3 and assigns provider-scoped permissions. The setup-check path supports the three test operations outside of ingestion. If the test path is versioned, cleanup targets the version the toolkit wrote. Overture hosts the canonical license separately from the provider’s uploaded files and publishes inHotel’s technical and support documentation for the toolkit to retrieve through MCP.
-->

---

<p class="label">Provider handoff</p>

# Overture hands off to inHotel

<p class="lede">Overture gives inHotel’s technical contact the provider credential, assigned locations, and setup guidance.</p>

<div class="columns">
  <div>
    <p class="label">For inHotel’s technical contact</p>
    <div class="prompt">
      <p>“Install the <code>overture-data-provider-toolkit</code> plugin in Claude or Codex.”</p>
      <p>The plugin includes Overture-maintained agent skills for setup and delivery.</p>
    </div>
  </div>
  <div>
    <p class="label">Handoff details</p>
    <div class="fact">
      <strong>Provider identity and access</strong>
      <span>Issue the provider credential securely and share the assigned S3 access details.</span>
    </div>
    <div class="fact">
      <strong>Submission expectations</strong>
      <span>Share the canonical license location and provider-specific delivery instructions.</span>
    </div>
    <div class="fact">
      <strong>Documentation and support</strong>
      <span>Give inHotel the MCP connection for technical documentation and the support route for setup.</span>
    </div>
  </div>
</div>

<p class="question">Who owns the handoff and confirms the provider’s setup can start?</p>

<div class="foot">
  <span>Story 01 · Overture onboarding</span>
</div>

<!--
Close with the handoff between the two stories. The inHotel technical contact gets the Claude or Codex plugin with Overture-maintained skills, the provider credential, and the links to the canonical license and MCP documentation. Story 02 confirms that each part of this setup works.
-->

---
class: summit-divider
---

<div class="divider-heading">
  <p>Story 02</p>

# Overture Data Provider Toolkit setup

</div>

<!--
Switch to the provider’s technical setup once the handoff is complete.
-->

---
class: story opening
---

<p class="label">Story 02 · Data Provider Toolkit</p>

# Azam prepares inHotel’s workspace

<p class="lede">Azam needs to know what Overture expects and whether he can deliver the first Places drop.</p>

<div class="assumptions">
  <p class="label">Context and assumptions</p>
  <ul>
    <li>Overture has onboarded inHotel as a data provider.</li>
    <li>inHotel and Overture have agreed on the data license.</li>
    <li>Overture has provisioned inHotel’s S3 access and issued a provider credential.</li>
  </ul>
</div>

<figure class="azam-character">
  <div class="character-art" role="img" aria-label="Full-body cartoon of Azam smiling in a navy blazer"></div>
  <figcaption>
    <strong>Azam</strong>
    <span>inHotel technical contact</span>
  </figcaption>
</figure>

<div class="foot">
  <span>Story 02 · Toolkit setup</span>
</div>

<!--
Introduce Azam, inHotel’s technical contact. Overture has completed the handoff. The licensing terms are agreed and the approved record is available. inHotel’s S3 access, provider credential, and provider-specific technical and support documentation are in place for production setup.
-->

---

<p class="label">First-time setup</p>

# Azam installs and tests the toolkit

<p class="lede">Azam verifies access and installs the dependencies for data preparation.</p>

<div class="columns">
  <div>
    <div class="handoff-person">
      <span class="portrait-art" role="img" aria-label="Illustrated portrait of Azam"></span>
      <div>
        <strong>Azam</strong>
        <span>inHotel technical contact</span>
      </div>
    </div>
    <div class="prompt">
      <p>“Install Overture Data Provider Toolkit plugin and test it.”</p>
      <p>Azam supplies the provider credential through secure setup. It identifies him as <code>inhotel</code>.</p>
    </div>
  </div>
  <div>
    <p class="label">Setup results</p>
    <div class="fact">
      <strong>S3 read, write, and delete pass</strong>
      <span>Write a synthetic object, read it back, and delete it from inHotel’s assigned test path.</span>
    </div>
    <div class="fact">
      <strong>License JSON retrieved</strong>
      <span>Fetch Overture’s current approved <code>license-overture-inhotel.json</code>.</span>
    </div>
    <div class="fact">
      <strong>Schema tools installed</strong>
      <span>Download and install the latest <code>overture-schema</code> Pydantic package.</span>
    </div>
    <div class="fact">
      <strong>Documentation MCP responds</strong>
      <span>Test access to Overture's generic and optionally inHotel-specific technical and support documentation.</span>
    </div>
  </div>
</div>

<div class="foot">
  <span>Story 02 · Toolkit setup</span>
</div>

<!--
The toolkit checks a synthetic object at a unique key outside the ingestion trigger and reports read, write, and delete results separately. If S3 versioning applies, cleanup targets the uploaded version. The toolkit confirms the license revision and reports the installed Pydantic package version and documentation access. This completes environment setup. Azam maps and validates Places data in Story 03.
-->

---
class: summit-divider
---

<div class="divider-heading">
  <p>Story 03</p>

# Prepare and deliver a full Places drop

</div>

<!--
Azam’s workspace is ready. Follow him as he tests a mapping locally, builds a full licensed snapshot, and hands it off to Overture.
-->

---
class: story process-opening
---

<p class="label">Schema normalization</p>

# Azam tests a Places schema mapping

<p class="lede">Azam gives his agent the folder with inHotel’s Places dump and source schema.</p>

<div class="columns">
  <div>
    <p class="label">Toolkit skill</p>
    <div class="prompt">
      <p><code>create_schema_mapping</code></p>
      <p>Set <code>theme</code> to <code>places</code> and create a mapping file Azam can review and reuse.</p>
    </div>
  </div>
  <div>
    <p class="label">From source fields to a tested mapping</p>
    <div class="fact">
      <strong>Analyze and map</strong>
      <span>Inspect the source structure and map fields to the Overture Places schema.</span>
    </div>
    <div class="fact">
      <strong>Apply the approved license</strong>
      <span>Enable only themes and attributes with an explicit grant.</span>
    </div>
    <div class="fact">
      <strong>Convert and validate 1,000 sample records</strong>
      <span>Run the Overture Places dataset validator on the converted sample.</span>
    </div>
    <div class="fact">
      <strong>Fix and rerun until the sample passes</strong>
      <span>Use Overture’s docs to iterate. Report conformance and exceptions, including missing attributes.</span>
    </div>
  </div>
</div>

<div class="foot"><span>Story 03 · Prepare and deliver a full Places drop</span></div>

<!--
The proposed create_schema_mapping skill takes a theme parameter, such as places, divisions, buildings, or addresses. It profiles the dump and generates a reusable mapping instruction file for the selected theme. Azam reviews the proposed mappings, including any source fields with ambiguous semantics. Record the source field, target payload path, stable license attribute ID, and target Overture schema version. Check the current approved license and the effective theme and attribute grants before enabling the mapping. Run validate_overture_places_dataset on a representative sample of about 1,000 records using the applicable Overture Pydantic models. Consult the provider documentation, fix and rerun until blocking errors are resolved, and return a structured pass or fail result with record and field details, blocking errors, and exceptions such as missing optional attributes. Keep this work local.
-->

---

<p class="label">Full package generation</p>

# Azam generates the full Places package

<p class="lede">The <code>generate_places_data_package</code> skill runs the reviewed mapping over the full export and verifies the result.</p>

<div class="columns">
  <div>
    <p class="label">Package structure</p>
    <div class="fact">
      <strong>Theme and drop type</strong>
      <span><code>places/full_drop/</code> contains the complete licensed snapshot.</span>
    </div>
    <div class="fact">
      <strong>Separate folders by permitted use</strong>
      <span><code>public/</code>, <code>overture_members/</code>, <code>overture_signals/</code>.</span>
    </div>
    <div class="fact">
      <strong>Standard file names</strong>
      <span>Include provider, dataset, drop type, version, and timestamp.</span>
    </div>
  </div>
  <div>
    <p class="label">Checks and metadata</p>
    <div class="fact">
      <strong>License and schema verification</strong>
      <span>Verify the theme, records, and attributes against the declared schema and license for the intended use.</span>
    </div>
    <div class="fact">
      <strong>Analytics in <code>manifest.json</code></strong>
      <span>Report record and POI totals, taxonomy breakdown, attributes present, and validation results.</span>
    </div>
    <div class="fact">
      <strong>Version advances after verified upload</strong>
      <span>Draft builds keep the current local version. A complete, verified S3 upload advances it.</span>
    </div>
  </div>
</div>

<p class="question">Azam has a validated, license-checked package ready to upload.</p>

<div class="foot"><span>Story 03 · Prepare and deliver a full Places drop</span></div>

<!--
The proposed generate_places_data_package skill builds the full licensed export with the approved mapping. The folder names public, overture_members, and overture_signals represent the exact license grants public, overture-members, and overture_signal. Determine eligibility from the intersection of the attribute permissions and the applicable theme permissions, with any overrides for individual records. A folder grants no additional rights. Validate each output against its declared schema and report exclusions or blocking failures. The manifest records provider and dataset identity, drop type, target schema version, license agreement and revision, package version, export timestamp, relative file paths and checksums, per-file counts, unique POI totals, taxonomy breakdown, present attributes, and validation results and exceptions. Count each POI once across permission folders.
-->

---

<p class="label">Data upload</p>

# Azam uploads the drop and hands it off

<p class="lede">Azam reviews the package, then explicitly approves upload and the GitHub handoff.</p>

<div class="columns">
  <div>
    <p class="label">Azam’s approvals</p>
    <div class="fact">
      <strong>Approve transmission to S3</strong>
      <span>Run <code>submit_places_to_overture</code>. The toolkit verifies the full upload and commits the local version.</span>
    </div>
    <div class="fact">
      <strong>Approve the handoff issue</strong>
      <span>After verifying delivery, Azam approves opening a GitHub issue with the drop version and manifest location.</span>
    </div>
  </div>
  <div>
    <p class="label">Overture’s GitHub Action</p>
    <div class="fact">
      <strong>Check the manifest</strong>
      <span>Validate required metadata and confirm the referenced files are present.</span>
    </div>
    <div class="fact">
      <strong class="passed">Overture takes over</strong>
      <span>Acknowledge receipt on the issue and confirm Overture owns processing.</span>
    </div>
  </div>
</div>

<p class="question">Once Overture acknowledges receipt, Azam can get back to his day.</p>

<div class="foot"><span>Story 03 · Prepare and deliver a full Places drop</span></div>

<!--
Propose one monotonically increasing drop version per provider and dataset. Build locally without consuming a version. Assign the next version for upload, upload the files to the provider’s isolated staging location, verify the package, then publish an immutable final manifest as the completion marker. Advance the locally recorded version only after confirming that marker in S3. Retry the same candidate version for an incomplete upload. If the response is lost, compare the remote manifest and checksums before advancing or retrying. Use one writer per stream or a conditional publish of the final manifest to avoid a version collision. Once a version is committed, changed content uses a new version. Opening the GitHub issue is a separate approval, and a failed issue creation can be retried for the same uploaded version. Overture’s green acknowledgment transfers ownership of processing to Overture. A failed manifest check returns to Azam for correction. Next, show how Azam sends ongoing Places Connect updates.
-->

---
class: summit-divider
---

<div class="divider-heading">
  <p>Story 04</p>

# Prepare and deliver owner-verified data increments

</div>

<!--
The full drop covers the complete licensed snapshot. This story follows the ongoing delivery of selected changes verified by business owners through Places Connect.
-->

---
class: story process-opening
---

<p class="label">Places Connect</p>

# Azam schedules owner-verified updates

<p class="lede">inHotel sends a batch of eligible business-owner-verified changes on an agreed schedule (e.g., daily).</p>

<div class="columns">
  <div>
    <p class="label">Example schedule</p>
    <div class="prompt">
      <p>One batch per day</p>
      <p>Azam selects which owner-verified changes to send and approves the recurring S3 upload.</p>
    </div>
  </div>
  <div>
    <p class="label">What a tool does each run</p>
    <div class="fact">
      <strong>Select new eligible events</strong>
      <span>Collect approved changes since the last confirmed upload.</span>
    </div>
    <div class="fact">
      <strong>Normalize, validate, and package</strong>
      <span>Apply the Places Connect schema and license checks. Write the events and batch manifest.</span>
    </div>
    <div class="fact">
      <strong>Upload the increment to S3</strong>
      <span>Deliver it under <code>places/places_connect/</code>. Advance the checkpoint after verifying the upload.</span>
    </div>
  </div>
</div>

<div class="foot"><span>Story 04 · Prepare and deliver owner-verified data increments</span></div>

<!--
Daily is an example cadence. Azam approves the recurring submission and its scope. The toolkit sends selected Places Connect events with the required verification metadata and only the licensed fields. Record the batch identity, schema version, event count, and validation results in the manifest. Keep a separate checkpoint for the incremental feed. Retry an incomplete upload as the same batch and advance the checkpoint after the files and manifest are verified in S3. Confirm the exact event fields, manifest format, and cadence with Overture. Overture’s intake then receives either a full drop or an increment.
-->

---
class: summit-divider warren-divider
---

<div class="divider-heading">
  <p>Story 05</p>

# How Overture handles inHotel’s data drops

</div>

<figure class="warren-character">
  <div class="character-art" role="img" aria-label="Full-body caricature of Warren smiling in a plaid shirt"></div>
  <figcaption>Warren</figcaption>
</figure>

<!--
Switch to Overture’s side. Warren handles exceptions for both full Places drops and scheduled owner-verified increments.
-->

---
class: story brief-slide
---

<p class="label">Story 05 · Overture intake</p>

# Overture checks every drop automatically

<p class="lede">The same intake workflow handles full Places drops and scheduled owner-verified increments.</p>

<div class="brief-grid">
  <article>
    <h2>Verify delivery</h2>
    <p>A GitHub Action checks the provider identity, manifest, and files in S3.</p>
  </article>
  <article>
    <h2>Assess quality</h2>
    <p>Warren’s tool runs baseline quality checks using the dataset profile and validation results.</p>
  </article>
  <article>
    <h2>Route exceptions</h2>
    <p>Routine submissions continue automatically. The tool flags exceptions for Warren to review.</p>
  </article>
</div>

<p class="brief-takeaway">Azam sees receipt and quality status via the Toolkit. Overture owns formal acceptance and publication.</p>

<!--
Both kinds of submission land in provider-isolated S3 storage with a payload and manifest. Overture triggers intake when a submission completes and verifies the authenticated provider, required manifest fields, and file references. Warren’s automated tool assesses basic quality using the dataset profile and structured validation results. Routine drops proceed without his intervention, so his workload scales with flagged exceptions. Azam sees receipt and quality status in the Toolkit and gets actionable feedback if a correction is needed. Overture still needs to define which checks block intake and which exceptions require a reviewer. Formal license acceptance and publication remain Overture decisions. The intake automation runs on Overture’s side.
-->

---
class: story brief-slide solution-summary
---

# Solution Summary

<p class="lede">Providers submit Places data themselves, and Overture spends less time on intake.</p>

<div class="outcome-comparison">
  <table class="outcome-panel" aria-label="Places submissions before and after the Toolkit">
    <thead>
      <tr><th scope="col">Before</th><th scope="col">After</th></tr>
    </thead>
    <tbody>
      <tr><td>Providers guess at formats and delivery cadence.</td><td>Guided full drops and scheduled owner-verified updates.</td></tr>
      <tr><td>Overture maps and checks each drop by hand.</td><td>Providers send standardized, license-checked packages with a manifest.</td></tr>
      <tr><td>Data integrity and license issues surface late.</td><td>Immediate validation feedback and analytics.</td></tr>
      <tr><td>Routine review depends on one analyst.</td><td>Automated checks handle routine drops. An analyst reviews exceptions.</td></tr>
    </tbody>
  </table>
  <div class="team-celebration" role="img" aria-label="Elliot, Jan, Azam, and Warren celebrating with a four-way high-five"></div>
</div>

<!--
The draft requirements describe bespoke formats, inconsistent delivery, and manual review that delays feedback and estimates of new Places. The Toolkit gives providers a repeatable way to map, validate, and license-check their data before submitting it with a manifest. Providers can fix issues early. Arriving with consistent profiles and validation results lets Overture estimate potential additions earlier and automate routine quality checks. Warren spends his review time on exceptions. Overture retains authority over formal license acceptance and publication.
-->
