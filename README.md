**THIS IS ONLY A DRAFT**

# INTRODUCTION

Nowadays, AI is everywhere in software, from the libraries that a project uses to the operating systems on which it runs and, of course, in the code itself. **The goal of this standard is to embrace the use of AI while ensuring software quality and human responsibility**.

This standard defines a set of principles and requirements without imposing specific tools or implementation methods. **Developers are responsible for tailoring and applying them according to the needs of their own projects**, benefiting both developers and end users.

Human-Led AI is an open, community-driven standard. **Everyone is encouraged to contribute through issues and pull requests to improve it over time.**

Developers who follow this standard can display the Human-Led AI badge in their README or anywhere else in their software.

Badge:

[![Human-Led AI](https://img.shields.io/badge/Human--Led-AI-2ea44f?style=for-the-badge)](https://github.com/human-led-ai/standard)

Code:

```markdown
[![Human-Led AI](https://img.shields.io/badge/Human--Led-AI-2ea44f?style=for-the-badge)](https://github.com/human-led-ai/standard)
```

# PRINCIPLES AND REQUIREMENTS

This chapter follows the Plan-Do-Check-Act (PDCA) cycle, organizing principles and requirements into four areas: Planning (PLAN), Implementation (DO), Testing (CHECK) and Improvement (ACT).

- [Planning (PLAN)](#planning-plan)
  - [PLN-01 - Planning and Research](#pln-01---planning-and-research)
  - [PLN-02 - Planning for Quality](#pln-02---planning-for-quality)
- [Implementation (DO)](#implementation-do)
  - [IMP-01 - Human Review of Implementation](#imp-01---human-review-of-implementation)
- [Testing (CHECK)](#testing-check)
  - [TST-01 - Operating Systems and Platforms](#tst-01---operating-systems-and-platforms)
  - [TST-02 - Automated Testing](#tst-02---automated-testing)
  - [TST-03 - Manual Testing](#tst-03---manual-testing)
  - [TST-04 - Performance, Scalability and Stress Testing](#tst-04---performance-scalability-and-stress-testing)
  - [TST-05 - Security Testing](#tst-05---security-testing)
  - [TST-06 - Automated Test Tools and Workflows](#tst-06---automated-test-tools-and-workflows)
- [Improvement (ACT)](#improvement-act)
  - [ACT-01 - Bug Fixing and User Reports](#act-01---bug-fixing-and-user-reports)
  - [ACT-02 - Issue Template](#act-02---issue-template)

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

### PLN-02 - Planning for Quality

**Objective**

Reduce the risk of breaking existing features when adding or changing functionality.

**Requirement**

Before implementing a new feature or changing existing behaviour, developers must document which existing features could be affected, directly or indirectly, and plan how to verify each one. For changes to core functionality, developers must identify the risks to the features that depend on it and plan how to reduce those risks.

**Implementation**

Start with what the feature changes, then trace which parts of your app share the same data or depend on the same rules. Use what you find to plan the checks in [Testing (CHECK)](#testing-check). You can ask AI to help you spot dependencies and review its suggestions against your code and how people use your app.

> I'm adding a way for staff to record book returns in my library app. A return updates the book's availability and the member's loan record. Help me trace which features use that information, including catalogue search, reservations and the member's loans page. What could break in each feature? Suggest ways to reduce those risks and checks I should plan before I start coding.

**Rationale**

A small change to a shared rule can cause several bugs in places that seem unrelated. AI may focus on the feature described in a prompt and miss dependencies elsewhere in the software.

## Implementation (DO)

### IMP-01 - Human Review of Implementation

**Objective**

Keep developers in control by making sure they understand how changes work and why they were built that way.

**Requirement**

Developers must personally review each implementation before accepting it, including changes made with AI. They must understand the change as a whole and be able to explain how the main parts work together, why important decisions were made and which other features could be affected. They must update or remove comments that the change makes inaccurate.

Developers may let AI finish an agreed change before reviewing it.

**Implementation**

Ask AI to walk you through what it built in plain language and point you to the files that matter. Follow up on decisions you don't understand. Use the explanation and the code to decide whether to accept the change or ask for a simpler approach.

- **Imports and dependencies.** Why is this import or new library needed? Ask what it brings in indirectly, which parts of the app will rely on it and whether the project already has code that can do the job.
- **Duplicated behaviour.** Does the same rule live in more than one place? Ask whether the paths that follow it can share one implementation.
- **File responsibilities.** Why was this code put in this file? If a file handles requests, selects tracks and saves playlists, ask how those responsibilities could be made easier to test and change.
- **Comments.** Keep comments that explain decisions or constraints. Ask AI to flag comments that repeat the code or no longer describe what it does.

> Walk me through playlist export in my app, from the preview to the saved playlist. Show me which file handles each step. Why did you add a library to write the playlist? What else does it bring in, and could code I already have do the job? Show me where the preview and the export job get their track selection rules. Flag any file taking on unrelated work and any comments that no longer match the code.

**Rationale**

AI can produce code that works for the immediate task and leaves the next change harder to make. Duplicated rules can drift apart, indirect dependencies can hide what a change affects, and stale comments can mislead both you and AI during future edits.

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

Say you're building a web app for a small library. You plan to support Edge on Windows and Safari on macOS and iOS. You expect 500 members, up to 20 using the app at once and a catalogue of 10,000 books. Searches should return within two seconds. Members can reserve books and view their own loans. Only staff can edit the catalogue.

- **Platform compatibility.** On each supported setup, open the app and check that a member can find and reserve a book.
- **Performance.** Use test data for 500 members and 10,000 books. Simulate 20 people using the app at once and check that searches return within two seconds.
- **Security.** Use two test member accounts and a staff account. Check that each member can see their own loans, that other members' loans stay private, and that only the staff account can edit the catalogue.

You can ask AI to draft a workflow for your platform checks.

> My library app supports Edge on Windows and Safari on macOS and iOS. The main tasks are finding and reserving a book. Draft a GitHub Actions workflow that runs these checks on the supported setups where automation is available and reports results for each operating system and browser. List any setups the workflow cannot cover and explain how I can check them separately.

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

Tell AI what your feature should do and which rules it needs to follow. Ask for tests you can run again after each change.

> When a member reserves an available book in my app, one reservation should appear in their account. If the same member tries to reserve the book again, their account should still show exactly one reservation for that book. Write automated tests for both cases using my project's existing test tools. Draft a GitHub Actions workflow that runs the same tests on Windows and macOS and reports which platform each result came from.

**Rationale**

When AI generates both the implementation and its tests, the same incorrect assumptions may be present in both. Passing automated tests does not necessarily prove that the implementation is correct.

### TST-03 - Manual Testing

**Objective**

Validate software behaviour and user experience through direct human interaction.

**Requirement**

Before release, developers must manually test new or changed behaviour and **every existing feature the change could affect**. They must follow a documented checklist that covers direct and indirect effects, including those identified in [Planning (PLAN)](#planning-plan). Automated testing must not replace human validation.

**Implementation**

AI can help create and maintain a manual testing checklist by analysing requirements, code changes, affected functionality and potential edge cases.

Describe what you want users to see and do in each affected feature, then ask AI to turn that into a checklist you can follow yourself.

> I'm adding book returns to my library app. When staff record a return, the member's account should show the loan as returned and search should show the book as available. Reserving that book should show a confirmation and add one reservation to the member's account. A book that's still on loan should show as unavailable.
>
> Draft a manual checklist covering the staff return screen, the member's loans page, catalogue search and reservations. Include what to set up, what to click and what should appear on the screen, including after a refresh. Flag any other features I should check.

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

If you don't have real usage data yet, ask AI to help create realistic test data and decide what to measure.

> I expect my library app to serve 500 members, hold 10,000 books and handle up to 20 people using it at once. Search results should appear within two seconds. Help me generate realistic test data at that scale, including books that share an author. Suggest searches that return different numbers of results. Propose a test that measures search times with 20 active users and repeats the test with 30 to see what happens above the expected load.
>
> If I can't generate realistic data or run the full workload, show me how to use measurements from smaller test runs to estimate performance at the planned scale. Explain the assumptions, give a range and list what I still need to measure.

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

Tell AI who should have access to what in your app, then ask for checks you can run with test accounts.

> In my app, members can see only their own loans, and only staff can edit the catalogue. After a member signs out, the loans page should require them to sign in again. Draft security checks using two test member accounts, one staff account and sample loan records. Include cases that should be allowed and cases that should be denied, with the expected result for each.

Developers must validate the findings. AI-based security reviews alone must not be considered sufficient evidence of software security.

**Rationale**

AI may generate functional code without properly considering its security implications. Combining AI-assisted analysis with established security testing methods and human validation reduces the risk of introducing vulnerabilities.

### TST-06 - Automated Test Tools and Workflows

**Objective**

Make automated tests and code quality checks easy to run again and their results easy to understand.

**Requirement**

Developers may choose automated testing and code quality tools that suit their project. They may run checks locally, through continuous integration (CI), or both.

**Implementation**

If you're unsure where to start, pick one check you can run locally. A short note with the setup, the command and where to see the result makes it easier to run again.

You may find these tools useful for different kinds of checks.

- **pytest** may help if you want to test Python functions or check how parts of a Python app work together.
- **Playwright** may help if you want to check what happens when someone uses your app in a browser.
- **GitHub Actions** is an option if you want to run your test commands automatically when you open or update a pull request.

You may also run code quality checks alongside tests. These tools examine the source code and point you to places worth reviewing.

- **Ruff or Flake8** for lint checks such as unused imports and undefined names. With Ruff, you can start with `ruff check`.
- **mypy** for type checks, such as spotting when code passes a number to a function that expects text.
- **SonarQube Cloud** for spotting duplicated code and functions that may be hard to follow.

> I'm testing book reservations in my Python library app. I want to check the reservation rules and see whether a member can find and reserve a book in the browser. Would pytest and Playwright fit those checks? Show me how I could run the tests and Ruff locally, and explain when adding GitHub Actions would help.

**Rationale**

Tests that rely on undocumented setup can give different results on different machines. Clear reports help you tell whether a feature failed, a test was skipped or the test environment failed to start.

## Improvement (ACT)

### ACT-01 - Bug Fixing and User Reports

**Objective**

Keep released software reliable by responding promptly to reported bugs.

**Requirement**

Developers must regularly review user reports in the project's issue tracker and keep those issues up to date. They must prioritise bug fixes over new features and address confirmed bugs promptly based on their severity and impact on users.

Before applying a fix, developers must try to reproduce the reported bug themselves when possible and record the outcome or any limits in the issue tracker. Before marking a bug as fixed, a developer must personally verify the corrected behaviour and check affected features as described in [Testing (CHECK)](#testing-check). They must repeat the original steps when possible and record the verification results in the issue tracker.

**Implementation**

Start with the user's report in GitHub Issues or whichever tracker you use. Check what the user did, what they expected and what happened. Ask for any missing details you need to reproduce the bug. Once you've checked the report, you can ask AI to help find the cause, make a fix and suggest checks you can run yourself.

> A user reports that a returned book still shows as unavailable in search after staff record its return. I followed their steps and saw the same result. The book should become available as soon as the return is saved. Help me find the cause and make a fix. List the steps I can repeat to verify the fix and flag other features that could be affected.

**Rationale**

Unresolved bugs make the features people already rely on less dependable. AI can misread incomplete reports, and a fix based on the wrong cause can leave the original bug in place.

### ACT-02 - Issue Template

**Objective**

Make it easy for users to report a bug with enough detail for a developer to reproduce it.

**Requirement**

Developers must publish a bug report template where users file issues. The template must include a checklist that asks for the software version, relevant operating system and platform details, steps to reproduce the bug, and the expected and actual behaviour. It must also ask for relevant logs or other evidence when available.

**Implementation**

Share a checklist like this in GitHub Issues or whichever tracker you use. Adapt the questions to how people install and use your software.

- [ ] **Software version.** Enter the version or build number you were using when you saw the bug.
- [ ] **Operating system and platform.** Include the operating system and its version, plus the browser, device or installation method where relevant.
- [ ] **Steps to reproduce.** List each step in order, including any setup or sample data needed. Say if it only happens sometimes.
- [ ] **Expected and actual behaviour.** Describe what you expected and what happened. Include any error message.
- [ ] **Logs or screenshots, if available.** Attach the relevant excerpt or screenshot after removing passwords, access tokens and personal information.

You can ask AI to draft the template using the details you need to reproduce a bug yourself.

> I maintain a self-hosted library app. To reproduce a bug, I need the app version, the browser and operating system versions, and whether the app runs in a container or directly on the host. Draft a short GitHub Issues template with a checklist. Ask for any setup needed, numbered steps, and what the user expected and saw. Include an optional field for a relevant log excerpt with sensitive details removed.

**Rationale**

The same steps can give different results across software versions or environments. Capturing those details in the first report reduces follow-up questions and helps you investigate sooner.
