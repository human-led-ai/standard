
# Contributing to Human-Led AI

Human-Led AI is an open, community-driven standard. Everyone is welcome to contribute by proposing new requirements, improving existing ones, reporting inconsistencies or sharing feedback through issues and pull requests.

To maintain consistency and quality across the standard, all contributions must follow the principles defined in this document, regardless of whether they are written manually or with the support of AI.

## 1. Principles of the Standard

- Human-Led AI is a standard, not a guide, tutorial or how-to document.
- The goal is to embrace the use of AI while ensuring software quality and human responsibility.
- The standard defines what must be achieved, without imposing specific implementation methods.
- Developers must be able to tailor the implementation to the nature, size, complexity and risks of their projects.
- AI is a supporting tool. Humans remain responsible for decisions, implementation and validation.
- The standard must remain independent of specific AI models, tools, programming languages and technologies.

## 2. Writing Style

All contributions must follow a consistent writing style:

- Use clear, natural and accessible English (approximately B2 level).
- Be concise, professional and technically accurate.
- Avoid unnecessary complexity, repetition and marketing language.
- Avoid overlapping concepts between different requirements.
- Use consistent terminology throughout the standard.
- Follow GitHub-compatible Markdown formatting.

## 3. Standard Organization

The standard follows the Plan-Do-Check-Act (PDCA) cycle.

| Category            | Prefix | Scope                                              |
| ------------------- | ------ | -------------------------------------------------- |
| Planning (PLAN)     | PLN    | Requirements, objectives, constraints and risks.   |
| Implementation (DO) | IMP    | Research, architectural decisions and development. |
| Testing (CHECK)     | TST    | Software verification and validation.              |
| Improvement (ACT)   | ACT    | Corrective actions and continuous improvement.     |

Each requirement must have a unique identifier consisting of its category prefix and a progressive number.

For example:

`### TST-01 - Operating Systems and Platforms`

Existing identifiers should not be changed or reused without a valid reason.

In the body of the standard, link to the full PDCA section when referring to a requirement. Keep direct links to individual requirements in the table of contents only.

## 4. Requirement Structure

Every requirement must follow the same four-section structure.

### Objective

Describe what the requirement aims to achieve. Keep it short and focused.

### Requirement

Define what must be done to comply with the standard. Requirements must be clear, actionable and, where possible, verifiable.

Avoid imposing specific implementation methods or tools.

### Implementation

Provide practical suggestions on how the requirement can be satisfied, including how AI can support the activity.

Examples, tools and methods should be considered possible approaches rather than mandatory solutions.

### Rationale

Explain why the requirement exists, what risks it addresses and why it is relevant in AI-assisted software development.

Avoid repeating the Objective or Requirement sections.

## 5. Requirement Terminology

The following terms must be used consistently:

| Term     | Meaning                                 |
| -------- | --------------------------------------- |
| **MUST** | A mandatory condition for compliance.   |
| **MAY**  | An optional action or permitted choice. |
