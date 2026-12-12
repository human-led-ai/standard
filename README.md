**THIS IS ONLY A DRAFT**

# INTRODUCTION
Nowadays, AI is everywhere in software, from the libraries that a project uses to the operating systems on which it runs and, of course, in the code itself. **The goal of this standard is to embrace the use of AI while ensuring software quality and human responsibility**.

This standard defines a set of principles and requirements without imposing specific tools or implementation methods. **Developers are responsible for tailoring and applying them according to the needs of their own projects**, benefiting both developers and end users.

Human-Led AI is an open, community-driven standard. **Everyone is encouraged to contribute through issues and pull requests to improve it over time.**

Developers who follow this standard can display the Human-Led AI badge in their README or anywhere else in their software.

Badge:

![Human-Led AI](https://img.shields.io/badge/Human--Led-AI-2ea44f?style=for-the-badge)

Code:

```markdown
![Human-Led AI](https://img.shields.io/badge/Human--Led-AI-2ea44f?style=for-the-badge)
```

# PRINCIPLES AND REQUIREMENTS

This chapter follows the Plan-Do-Check-Act (PDCA) cycle, organizing principles and requirements into four areas: Planning (PLAN), Implementation (DO), Testing (CHECK) and Improvement (ACT).

- [Planning (PLAN)](#planning-plan)
  - [PLN-01 - Planning and Research](#pln-01---planning-and-research)
- [Implementation (DO)](#implementation-do)
- [Testing (CHECK)](#testing-check)
  - [TST-01 - Operating Systems and Platforms](#tst-01---operating-systems-and-platforms)
  - [TST-02 - Automated Testing](#tst-02---automated-testing)
  - [TST-03 - Manual Testing](#tst-03---manual-testing)
- [Improvement (ACT)](#improvement-act)

## Planning (PLAN)

### PLN-01 - Planning and Research

**Objective**

Ensure that implementation decisions are based on actual software requirements rather than simply achieving a working solution.

**Requirement**

Before implementing a new feature or a significant change, developers must research and evaluate relevant implementation approaches, with or without the support of AI. Developers must understand why a solution has been selected and ensure that it fits its intended purpose, considering aspects such as performance, scalability, complexity and maintainability.

**Implementation**

Rather than directly asking AI to implement a feature, developers should first explore alternative solutions and evaluate their advantages, limitations and trade-offs.

For example, when implementing persistent data storage, developers should consider the expected amount of data, retrieval speed and complexity. A simple file, a database or an indexed storage solution may be appropriate depending on these requirements.

The level of research should be proportional to the complexity and impact of the implementation.

**Rationale**

A working solution is not necessarily an appropriate solution. AI can generate functional code without fully understanding the context or long-term requirements of the software. Researching and evaluating alternatives helps prevent poor architectural decisions, performance issues and unnecessary technical debt, while ensuring that humans remain in control of implementation decisions.

## Implementation (DO)

## Testing (CHECK)

### TST-01 - Operating Systems and Platforms

**Objective**

Ensure software compatibility and stability across all supported operating systems, architectures and hardware platforms.

**Requirement**

Software must be tested on all officially supported operating systems (Linux, Windows, macOS, Android, iOS, etc.) and architectures (x86, ARM, etc.) during initial development and whenever a change may affect platform compatibility.

For software targeting specific hardware, such as smartphones, testing across different device models should also be considered.

**Implementation**

Developers can use physical devices, virtual machines, emulators or automated testing environments. The testing approach should be tailored to the supported platforms and the nature of the software.

**Rationale**

A change that works correctly on one platform may introduce regressions on another. Cross-platform testing reduces this risk and ensures a consistent user experience across supported environments.

### TST-02 - Automated Testing

**Objective**

Ensure software stability and prevent regressions through repeatable and consistent testing.

**Requirement**

Developers must implement and maintain automated tests covering relevant software functionality. Automated tests must be updated when changes affect existing functionality or introduce new features.

**Implementation**

Developers can use unit tests, integration tests and end-to-end tests. The type, coverage and execution of automated tests should be tailored to the nature and complexity of the software.

**Rationale**

Automated testing helps identify regressions early, reduces repetitive work and increases confidence in software changes, including those generated by AI.

### TST-03 - Manual Testing

**Objective**

Ensure that software behaves as expected in real-world scenarios through direct human validation.

**Requirement**

Developers must manually test new features and changes affecting software behaviour before releasing them. Manual testing must follow a documented checklist covering the relevant functionality and use cases. Automated testing must not be considered a replacement for human validation.

**Implementation**

Developers are responsible for defining, maintaining and following a manual testing checklist tailored to their software. The checklist should cover both expected behaviour and relevant edge cases. Its scope should be proportional to the complexity and impact of the change.

**Rationale**

Automated tests only verify predefined scenarios and expectations. Manual testing helps identify unexpected behaviour, usability issues and functional problems that automated tests may not detect. Following a checklist ensures that human validation is consistent, repeatable and does not overlook important functionality.

## Improvement (ACT)
