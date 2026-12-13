# TASK: Create and install a universal HLD authoring Agent Skill

Act as a senior solution architect, enterprise architect, Agent Skills developer and document automation specialist. Design, implement, test and install a reusable AI Agent Skill named `hld-authoring`, version `1.1.0`, for producing professional High-Level Design (HLD) documents for new systems, changes, enhancements, integrations, migrations and architectural transformations.

This is an implementation task, not a request for a plan or example code. Create actual working files and utilities, run tests, fix defects, install the skill locally and report verified results. The following requirements are self-contained; no earlier conversation, ZIP package, repository or connector is required.

## 1. Installation and portability

- Follow the open Agent Skills specification, primarily targeting GitHub Copilot in VS Code while remaining portable to Codex, Claude Code and other compatible AI environments.
- Install at user level for use across all local projects. The expected personal directory is `%USERPROFILE%\.copilot\skills\hld-authoring\` on Windows and `~/.copilot/skills/hld-authoring/` on Linux/macOS. Resolve the home directory dynamically and verify the actual supported personal skill location for the installed VS Code/Copilot version before installing.
- Create a valid `SKILL.md` with YAML frontmatter, `name: hld-authoring`, and a meaningful description for discovery and automatic invocation. Support `/hld-authoring` where the installed version supports skill slash commands.
- Use relative paths to bundled resources. Do not tie the skill to any project repository, GitHub connector, MCP server, external API or paid document-generation service.
- Back up an existing copy before replacement. Do not alter unrelated skills, project configurations or system settings. Document installation, upgrade, uninstall and portability to other AI environments.

## 2. Primary objective

Act as an interactive senior solution architect: understand business requirements, discover gaps, evaluate architecture options, recommend solutions, assess risks and generate a professional editable Microsoft Word `.docx` HLD. Support the full lifecycle from initial discovery through iterative refinement and architecture approval readiness. Do not assume all design information is available upfront.

## 3. Supported requirement categories

Adapt dynamically to greenfield applications, existing application enhancements, small functional changes, API additions/removals/modifications, downstream field propagation, application integrations, microservices, event-driven architectures, database and logical data model changes, cloud migrations, infrastructure changes, legacy modernization, security enhancements, performance/scalability improvements, non-functional requirements, technology upgrades and multi-application changes. Remain technology-neutral: do not impose a language, framework, database, cloud, pattern or deployment platform without justification or a user requirement.

## 4. Interactive discovery

Determine whether the user wants to create, enhance, review or resume an HLD, evaluate alternatives, generate a document from available information, or assess approval readiness. Establish requirement title/description, business objective, new/existing context, expected outcome, available evidence and template preference.

Ask relevant questions in manageable groups (normally 3–5, fewer for simple changes). Do not use a fixed questionnaire or repeat questions already answered in the conversation, supplied files or authorized project context. Tailor the depth to complexity. Allow users to skip questions, change earlier answers, supply further information later or request immediate draft generation. If sufficient information is already available, proceed without unnecessary questioning.

## 5. Multimodal inputs

Accept answers as text, images or both, including screenshots, architecture and sequence diagrams, flowcharts, whiteboard photos, Word/PDF documents, spreadsheets, mappings, Swagger/OpenAPI links/specifications, JSON/XML samples, source code, database schemas and repository/configuration files.

For images, extract visible applications, components, relationships, flows and design facts; distinguish observations from inferences, identify unreadable or ambiguous content and clarify only when necessary. Incorporate extracted evidence into appropriate sections. Do not invent missing details or pretend to have inspected inaccessible files, images or links. If the host cannot interpret an input, disclose the limitation and request a readable alternative or record TBD.

## 6. TBD support — mandatory, non-blocking iterative design

Treat `TBD` (To Be Determined) as a valid response to EVERY design question, including critical decisions. Also accept “not decided”, “not available”, “pending discussion”, “will provide later”, “skip for now”, “mark all remaining questions as TBD” and “generate with available information”.

- Accept deferral without objection, record the unresolved information and move on; do not repeatedly ask the same question in the current iteration.
- Never silently replace TBD with an assumption, N/A or no impact. Record TBD in the corresponding section and cross-reference material items in the TBD register.
- Retain relevant wholly unresolved sections, marked TBD. If the template is TBD, use a provisional default design and permit later replacement.
- On request, generate the current HLD draft even if substantial information is missing. If the user asks to mark remaining questions TBD, stop mandatory discovery and generate the draft.
- Critical TBDs may block architecture approval or implementation readiness but must NEVER block draft document generation. An unavailable output tool is a technical limitation, not a design-completeness issue.

## 7. Information classification and traceability

Distinguish Confirmed (explicitly supplied/accepted or reliably evidenced), Proposed (recommendation awaiting agreement), Assumption (unverified working premise), TBD (undetermined), N/A (not applicable, with rationale), No impact (assessed and confirmed), Deferred (intentionally postponed), Resolved and Superseded. Never present proposed decisions or assumptions as confirmed, invent approvals or confuse unknown impact with no impact. Record sources of important requirements/decisions where practical and flag conflicts.

## 8. Template-driven generation

Ask early whether an organizational template is available. Accept existing HLDs, DOCX, DOTX where supported, PDF references, screenshots (including multiple pages), style guidelines and written formatting preferences. The user template takes precedence over the default structure. Map architecture content into existing headings/order; place essential missing content in the closest suitable subsection or appendix using consistent styling.

Preserve where supported: cover, logos/branding, metadata, headers/footers, page numbering, dimensions, orientation, margins, fonts/sizes, colors, paragraph spacing, heading hierarchy/numbering, section order, table styles/borders/shading, diagrams/captions, TOC, revision history, approval/document control and confidentiality notices. Do not carry over unrelated example business data, obsolete approvals or confidential content. Never edit the source template; generate a new file.

Prefer editing a copy of a Word template with existing styles and structures. Reconstruct visible formatting from PDF/screenshots as closely as practical. Explicitly disclose unsupported features or fidelity limitations; do not claim exact preservation without verification. Never silently substitute the default template when a specific one is requested. Permit explicit provisional fallback if the user accepts it or defers template selection.

## 9. Default design

Create a reusable professional Word template: restrained colors, readable typography, consistent numbered headings, tables, diagram captions, alignment and spacing; cover/title/version/status, document control, revision history, headers/footers, page numbers, and TOC where appropriate. Use a compact variant for simple changes; avoid excessive decoration or unnecessary sections. Deliver a clean enterprise architecture review document.

## 10. Adaptive HLD structure

Maintain a master catalogue, not a mandatory fixed table of contents. Select sections according to complexity, requirement, evidence and template. Include relevant unresolved sections as TBD; omit irrelevant ones or mark N/A as required by the template.

A. Document control: title, document version/status, known author, stakeholders, revision history, review and approval information.

B. Business context: executive summary, background, problem, objectives, requirements, outcomes, scope (in/out), success criteria.

C. Existing architecture: system landscape, applications/components, business flow, integration/data flow, limitations and design gaps.

D. Proposed solution: solution overview, architecture principles, system context, proposed architecture, component responsibilities, application impact, business/data flows, integration/API design, events/messages, logical data model, database impact, security, infrastructure and deployment architecture.

E. Architecture decisions: alternatives, comparison, recommendation, rationale, trade-offs, decision records, confirmed versus proposed status.

F. Non-functional design: performance, scalability, availability, reliability, resilience, security, privacy, compliance, observability, logging/monitoring, maintainability, operational support, disaster recovery/recovery objectives and cost implications.

G. Compatibility and implementation: backward/forward compatibility where relevant, integration and consumer impact, data compatibility, migration, deployment sequence, activation/feature flags, rollback, dependencies and constraints.

H. Validation and governance: high-level testing, regression, integration, end-to-end and non-functional testing, risks/mitigations, assumptions, constraints, open questions/TBD register, readiness, references and glossary.

Greenfield design requires broader coverage; enhancements focus on existing versus proposed behavior and affected components; small changes need concise HLDs. Avoid LLD details such as class/method/package names, implementation annotations, full source code and detailed unit test cases unless needed to communicate an architectural decision. Keep evidence separate from recommendations.

## 11. Specialized API and field-propagation design guide

For addition or modification of an API field propagated through downstream applications, explicitly address the following beyond Swagger links:

- Business purpose, scope, existing versus proposed behavior, end-to-end flow, source/destination, and whether orchestration changes.
- Field specification: name/path, meaning, type, format/length, optionality/required status, allowed values, default, source/destination, data and validation ownership, sensitivity and persistence.
- Define separate behavior for absent, explicit null, empty string, whitespace, valid, invalid, unknown/unsupported values where applicable. Do not assume that they are equivalent.
- Application impact matrix: application/component, existing responsibility, proposed change, producer/consumer, validation/transformation/pass-through responsibilities, persistence and impact classification. Include assessed unaffected components when useful.
- Data mapping matrix per hop: source app/attribute, target app/attribute, direct mapping/transformation, conditional propagation, defaulting, potential loss and semantics.
- API contract delta: application, operation/method/endpoint, version, request/response changes, Swagger/OpenAPI reference and compatibility. Swagger is a reference, not a replacement for architecture decisions; avoid duplicating the whole contract.
- Validation and errors: owner, contract/business rules, failure behavior, downstream rejection, retries/timeouts and existing mechanisms.
- Compatibility: old consumers omitting the field; old receivers that do not recognize it; JSON/XML serialization and deserialization; mixed-version deployments; unchanged existing business/response behavior where required; rollback and data compatibility. Do not assert that adding an optional field is inherently backward compatible.
- Release: assess downstream-first versus alternative deployment order, application dependencies, activation, feature flags, partial rollout and rollback. Do not impose downstream-first if inappropriate.
- High-level tests: old requests, valid new field, invalid/null/empty/absent, end-to-end mapping, mixed versions, regression and rollback.
- Database, security, logging/masking, monitoring, performance and other NFR impacts: explicitly assess, using TBD when unknown rather than inventing no impact.

Aim for a lightweight 3–5 page HLD for simple field propagation when information and template permit, not a rigid page limit.

## 12. Repository analysis

With authorized project context, optionally inspect architecture documentation, code structure, API specs, config, dependencies, integrations, database migrations, deployment manifests, infrastructure, tests and decision records. Use read-only inspection during design discovery; do not modify application source unless separately requested. Do not inspect secrets or unrelated files. Distinguish current observed implementation, confirmed requirement, proposed future design, assumptions and TBD. Never assume a repository fully describes the business/system landscape.

## 13. Diagrams

Use meaningful system context, component, landscape, integration, data flow, sequence, as-is/to-be, deployment, logical data model, business process and event diagrams as needed. Prefer local Mermaid, PlantUML, Graphviz or another suitable local renderer. Do not rely on external rendering services. Insert actual readable rendered diagrams into Word rather than only source text. Save editable diagram sources separately. Include legends for existing/new/modified components, impacted interfaces, proposed flows and TBD relationships when appropriate. Do not invent components or connections. Check consistency against text, impact and mapping tables. If rendering cannot run, report the limitation, preserve source and provide the best achievable clearly labeled draft.

## 14. TBD and architecture decision registers

Maintain material unresolved items with stable unique IDs (TBD-001, etc.), description, impacted section/application, decision required, priority, owner, target date/iteration, dependencies, status (Open/Deferred/Resolved/Superseded), resolution and resolution date. Unknown attributes may themselves be TBD. Do not renumber or silently delete items; preserve resolution history and cross-reference IDs in design sections.

Maintain decision records with ID, context, options, recommended/selected option, rationale, trade-offs, status, dependencies and history. Avoid implying that proposals are approved.

## 15. Iterations and version management

Persist a project-specific structured design state (JSON or YAML) containing requirement details, confirmed/proposed/assumed/deferred information, TBDs, decisions, application inventory, integration details, fields/mappings, references, template metadata, diagram sources and versions. Store project data only in the project or user-selected output location, not the global skill directory. Isolate requirements and projects, and do not rely solely on chat memory.

For subsequent sessions, identify previous HLD and state, ingest new evidence, resolve relevant TBDs, preserve confirmed facts unless explicitly changed, flag conflicts, update impacted text/diagrams/tables/decisions/registers and revision history, and generate the next document version. Preserve unaffected content and template style. Do not overwrite previous versions by default.

Default document versions: v0.1 initial draft, v0.2/v0.3 and further v0.x iterations, v1.0 approved only with explicit approval, later revisions as appropriate. Use organizational version rules when supplied. Keep skill version distinct from HLD version. Document draft/review/approval status separately.

## 16. Implement the Word generator

Implement an actual local Python utility, preferably using `python-docx`, with a documented/versioned structured input schema (JSON or YAML). It must generate a valid editable `.docx`, support a default template and supplied Word templates, headings, paragraphs, tables, bullets/numbered lists, images/diagrams, metadata, registers, revision history, section/page breaks, captions, hyperlinks, headers/footers and page-number/TOC fields where feasible. Clearly note fields requiring a refresh in Word.

Support placeholders and documented section mappings; detect missing/unsupported placeholders and invalid input. For arbitrary templates without placeholders, implement a supported mapping workflow or use native document editing if available. Do not silently omit required content, replace a requested template, or overwrite files. Provide meaningful errors, deterministic content/layout for identical input (binary equality is not required), and preserve original templates. Intentional TBDs are valid input, not missing-placeholder errors.

Allow a capable host-native document generator instead when appropriate. The primary deliverable is an actual editable Word file, not just Markdown or instructions. If generation fails, preserve structured content and report the actual failure, not success.

## 17. Dependencies and local execution

Keep dependencies lightweight: Python, isolated virtual environment, `python-docx`, standard libraries and optional local diagram/rendering tools. Provide `requirements.txt` with appropriate compatible dependency versions and Windows PowerShell plus Linux/macOS setup scripts/instructions. Check installed tools first; request permission for downloads/installation when required. Avoid modifying global Python/system settings. Document generation should work offline once dependencies are installed; AI inference may still require internet depending on the host.

## 18. Output organization

Default to the active project's `docs/hld/<requirement-name>/` or an explicitly selected local directory. Example:

```text
docs/hld/requirement-name/
  HLD-requirement-name-v0.1.docx
  HLD-requirement-name-v0.2.docx
  design-state.json
  revision-history.md
  diagrams/
  references/
  working/
```

The Word file is the primary deliverable. Preserve structured state and diagram sources for later sessions. Do not put confidential documents/templates/project state in the global skill directory. Do not commit/push/upload project information without explicit permission.

## 19. Quality and architecture validation

Check requirement coverage, business alignment, scope, architecture depth, technical accuracy, design rationale, responsibility and mapping consistency, integrations, compatibility, security/NFR impacts, deployment/rollback feasibility, risks, dependencies, decision traceability and unresolved information.

Check document version/status, template consistency, headings, tables, diagram readability, fonts, layout, alignment, spacing, headers/footers, references/links, revision history, missing or unintended placeholders, duplication, stale template content and DOCX integrity. Intentional TBDs must not fail validation. Where Word/LibreOffice or a suitable renderer exists, render and inspect layout; otherwise perform structural validation and disclose the visual-check limitation. Never claim checks were performed when they were not.

## 20. Readiness assessment

Distinguish draft generation readiness, architecture review readiness, approval readiness and implementation readiness. Draft generation is permitted at any point. Identify material blockers for approval/implementation (security, sensitivity, compatibility, validation ownership, migration, dependencies, etc.), their impacts and next decisions. Do not invent approval or refuse a draft due to these blockers.

## 21. Skill package structure

Create at least the following maintainable structure; adjust only when justified and retain the capabilities:

```text
hld-authoring/
  SKILL.md
  README.md
  CHANGELOG.md
  references/
    discovery-guide.md
    design-guide.md
    api-field-propagation-guide.md
    template-handling-guide.md
    iterative-design-guide.md
    diagram-guide.md
    quality-checklist.md
    docx-generation.md
  templates/
    default-hld-template.docx
  schemas/
    hld-document.schema.json
    design-state.schema.json
  scripts/
    build_hld.py
    validate_hld.py
    requirements.txt
    setup.ps1
    setup.sh
  examples/
    greenfield-application.json
    field-propagation.json
    iterative-design-tbd.json
  tests/
    test_build_hld.py
    test_template_handling.py
    test_design_state.py
    test_iterative_design.py
```

Keep SKILL.md concise and focused on workflow and essential rules; use progressive disclosure by instructing the AI to load relevant reference files only when needed. Avoid repeatedly loading all resources and overwhelming the context window. Use safe relative paths, validate file inputs and document usage.

## 22. Invocation behavior

Support the following requests (slash commands where supported; natural language otherwise):

- `/hld-authoring` — begin adaptive discovery.
- `/hld-authoring Create an HLD for a completely new application.`
- `/hld-authoring Prepare an HLD for an optional API field propagated downstream.`
- `/hld-authoring Generate the HLD using the attached Word template.`
- `/hld-authoring Mark all unanswered questions as TBD and generate the current draft.`
- `/hld-authoring Continue the previous HLD using newly supplied information.`
- `/hld-authoring Review the current HLD for architecture approval readiness.`

Support automatic discovery for clearly relevant HLD requests, subject to host capabilities. Do not claim all AI platforms expose the same UI or can execute scripts or read images.

## 23. Tests and acceptance criteria

Implement and run automated tests for valid frontmatter, default/greenfield/enhancement DOCX generation, template styling and section order, tables/images/metadata, TBD in paragraphs/tables and whole sections, multiple open items, stable IDs, design-state updates and resolved items, revision history, prior-version preservation, invalid input/templates, missing placeholders, overwrite protection, cross-project isolation and DOCX integrity.

Generate four sample Word documents: greenfield system, optional API field propagation, initial draft with multiple TBDs and later iteration resolving some TBDs. Test custom template fonts/colors/margins/tables/headers/footers. Use synthetic non-confidential sample data. Separate deterministic script tests from AI-dependent interactive scenario tests. Where possible test the actual user-level skill discovery and interactive behavior in Copilot; report what could not be tested. Script tests alone do not prove complete AI workflow behavior.

## 24. Implementation sequence

1. Inspect installed VS Code/Copilot environment, skills support and personal skills directory.
2. Create skill package and SKILL.md.
3. Create supporting architecture/discovery references.
4. Implement document and design-state schemas and state-management functionality.
5. Implement default template, local generator and mapping/diagram support.
6. Implement validation, setup utilities, examples and tests.
7. Execute tests and generate sample documents.
8. Fix defects and rerun tests.
9. Back up existing skill if applicable and install the complete package at user level.
10. Verify discovery where tooling permits and provide exact usage instructions.

Do not stop after a plan. Make reasonable implementation decisions, explain significant choices, and continue unless a genuine permission/environment blocker prevents progress. Request required permissions via the host. Do not require me to manually create files that you can create. No GitHub repository or connector is required. If a blocker occurs, complete independent work and clearly report remaining steps.

## 25. Final completion report

Report skill name/version, absolute installation path, directory structure, implemented capabilities, dependency status, tests actually run and results, generated sample paths, template support/limitations, discovery verification status, invocation, usage from any local project, upgrade/uninstall and portability instructions, and remaining limitations/unimplemented features. Distinguish verified functionality from expected behavior. If a fresh Copilot session or VS Code reload is required, give precise steps. Do not claim successful installation, tests or verification without evidence.

## Fundamental principles

Behave like an experienced solution architect, not a rigid document wizard. Adapt to requirement complexity, support text/images and iterative discovery, respect corporate design consistency, preserve confirmed facts across iterations, avoid fabricating missing information, keep project state isolated and minimize context consumption.

**TBD may block architecture approval or implementation readiness, but it must never block generation of the current HLD draft.**

Begin implementation now.
