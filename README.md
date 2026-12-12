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
  - [TST-04 - Performance, Scalability and Stress Testing](#tst-04---performance-scalability-and-stress-testing)
  - [TST-05 - Security Testing](#tst-05---security-testing)
- [Improvement (ACT)](#improvement-act)

## Planning (PLAN)

### PLN-01 - Planning and Research

**Objective**

Ensure that implementation decisions are based on actual software requirements rather than simply achieving a working solution.

**Requirement**

Before implementing a new feature or a significant change, developers must research and evaluate relevant implementation approaches, with or without the support of AI. Developers must understand why a solution has been selected and ensure that it fits its intended purpose, considering aspects such as performance, scalability, complexity and maintainability.

During planning, developers must document the supported platforms and the expected workload, including the number of users and amount of data. Where applicable, they must estimate how many people may use the software at the same time and set measurable performance targets.

Developers must also document relevant security risks and requirements. Where applicable, they must define which data needs protection and who can access it or perform restricted actions.

**Implementation**

Developers can ask AI to compare possible approaches and explain their trade-offs. Give it the expected workload, the tasks users will perform and the conditions the software must meet. For example, a developer planning a self-hosted music catalogue could ask the following.

> I plan to host a music catalogue on my own computer. One person will use it at a time, and the database will contain more than one million tracks. Each track record has a title, artist, album, duration and date added. Users search by title or artist and can sort the results by date added.
>
> Use the time from submitting a search to seeing the first page of results as the response time. Two seconds or less is fast. More than two seconds and up to five seconds is slow. Anything over five seconds is unacceptable. Compare ways to organise the records and suggest which fields might need an index to speed up searches. Explain how I could test the options on the host computer using realistic data at the planned scale.
>
> Compare access on a local network (LAN) with access over the internet. For a LAN-only setup, consider whether a single password-protected account fits who can reach the app and what data it holds. For internet access, explain how users would sign in and out, how long they would stay signed in and how access tokens would expire or be revoked if other apps need to connect.

Developers should review the options and use the planned workload and access rules to define the checks in [Testing (CHECK)](#testing-check).

The level of research should be proportional to the complexity and impact of the implementation.

**Rationale**

A working solution is not necessarily an appropriate solution. AI can generate functional code without fully understanding the context or long-term requirements of the software. Researching and evaluating alternatives helps prevent poor architectural decisions, performance issues and unnecessary technical debt, while ensuring that humans remain in control of implementation decisions.

## Implementation (DO)

## Testing (CHECK)

### TST-01 - Operating Systems and Platforms

**Objective**

Ensure software compatibility across all supported operating systems, architectures and hardware platforms.

**Requirement**

Before the initial release and whenever a change may affect platform compatibility, developers must test the software on all officially supported operating systems (Linux, Windows, macOS, Android, iOS, etc.) and architectures (x86, ARM, etc.) documented in [Planning (PLAN)](#planning-plan).

For software targeting specific hardware, such as smartphones, testing across different device models should also be considered.

**Implementation**

Developers can use AI to identify platform-specific code, potential compatibility issues and missing test scenarios. AI can also help create automated testing pipelines for different environments.

Physical devices, virtual machines, emulators or automated testing environments can be used to validate the results. AI predictions alone must not be considered evidence of compatibility.

For example, a small library plans to support its web app on Windows with Edge, macOS with Safari and iOS with Safari. It expects 500 members, up to 20 using the app at once and a catalogue of 10,000 books. Searches should return within two seconds. Members can reserve books and view their own loans. Only staff can edit the catalogue.

- **Platform compatibility.** On each supported setup, open the app and check that a member can find and reserve a book.
- **Performance.** Use test data for 500 members and 10,000 books. Simulate 20 people using the app at once and check that searches return within two seconds.
- **Security.** Use two test member accounts and a staff account. Check that each member can see their own loans, that other members' loans stay private, and that only the staff account can edit the catalogue.

**Rationale**

AI may generate code based on assumptions about the operating system or architecture. A solution that works in the developer's environment may not work on other supported platforms.

### TST-02 - Automated Testing

**Objective**

Ensure functional correctness and prevent regressions through repeatable and consistent testing.

**Requirement**

Developers must implement and maintain automated tests covering relevant software functionality. Tests must be updated when changes affect existing functionality or introduce new features.

Developers must understand and review the tests to ensure that they validate the expected behaviour rather than simply the current implementation.

**Implementation**

AI can help identify test scenarios, generate unit, integration and end-to-end tests, and identify gaps in existing test coverage.

When using AI, developers should provide the expected software behaviour and requirements, rather than simply asking it to generate tests based on the existing code.

**Rationale**

When AI generates both the implementation and its tests, the same incorrect assumptions may be present in both. Passing automated tests does not necessarily prove that the implementation is correct.

### TST-03 - Manual Testing

**Objective**

Validate software behaviour and user experience through direct human interaction.

**Requirement**

Developers must manually test new features and changes affecting software behaviour before releasing them. Manual testing must follow a documented checklist. Automated testing must not replace human validation.

**Implementation**

AI can help create and maintain a manual testing checklist by analysing requirements, code changes, affected functionality and potential edge cases.

Developers must review the checklist, personally execute the relevant tests and validate the results.

**Rationale**

AI and automated tests may overlook unexpected behaviour, usability issues or real-world scenarios. Direct human interaction with the software is essential to ensure that it behaves as intended.

### TST-04 - Performance, Scalability and Stress Testing

**Objective**

Ensure that the software architecture can handle expected workloads, scale efficiently and remain reliable under demanding conditions.

**Requirement**

Developers must validate the performance, scalability and resilience of the software against the requirements and workload targets documented in [Planning (PLAN)](#planning-plan), including the expected number of users and amount of data.

Testing must consider different workload sizes, concurrent operations and resource limitations, where applicable. Developers must also evaluate how the software behaves when its expected operating limits are exceeded.

**Implementation**

AI can help identify potential architectural bottlenecks, inefficient algorithms and resource-intensive operations. It can also generate benchmarking scripts, synthetic datasets, load tests and stress testing scenarios.

Developers must execute the tests, measure actual performance and evaluate the results against the defined requirements. AI estimates must not replace real measurements.

Testing should reflect the expected workloads of the users, rather than only those of the developers.

**Rationale**

AI may generate a functional solution without considering its scalability. An implementation that performs well with 10,000 records may become unusable with 100,000 or more. This is particularly important for open-source software, where users may have very different environments, resources and workloads.

### TST-05 - Security Testing

**Objective**

Identify security vulnerabilities and reduce the risk of unauthorized access, data exposure and malicious use of the software.

**Requirement**

Developers must verify the security requirements documented in [Planning (PLAN)](#planning-plan) and test scenarios based on the identified risks. Testing must account for the architecture and intended use of the software and cover relevant attack surfaces, external dependencies and changes that may introduce vulnerabilities.

Developers must review security findings and address unacceptable risks before releasing the software.

**Implementation**

AI can help identify potential vulnerabilities, analyse attack surfaces, generate security test scenarios and review code from a security perspective.

Developers can combine AI-assisted analysis with established security testing methods and tools, such as static and dynamic analysis, dependency scanning, secret detection, fuzz testing and penetration testing.

Where applicable, testing should cover authentication, authorization, input validation, data protection and resource exhaustion.

Developers must validate the findings. AI-based security reviews alone must not be considered sufficient evidence of software security.

**Rationale**

AI may generate functional code without properly considering its security implications. Combining AI-assisted analysis with established security testing methods and human validation reduces the risk of introducing vulnerabilities.

## Improvement (ACT)
