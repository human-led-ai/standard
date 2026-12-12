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
- [Improvement (ACT)](#improvement-act)
  - [ACT-01 - Bug Fixing and User Reports](#act-01---bug-fixing-and-user-reports)
  - [ACT-02 - Issue Template](#act-02---issue-template)

## Planning (PLAN)

**Objective**

**Requirement**

**Implementation**

**Rationale**

### PLN-01 - Planning and Research

**Objective**

Ensure that implementation decisions are based on actual software requirements rather than simply achieving a working solution.

**Requirement**

Before implementing a new feature, developers must describe it in detail, not only its functional goal. The description must define the other requirements that matter for the feature, such as:

- **Performance:** the expected response time for a given input.
- **Resource usage:** the acceptable use of CPU, memory and disk.
- **Security:** where the software will run, such as on a local network or on the internet, and who can access it.

**Implementation**

AI can help you brainstorm requirements, but it cannot guess them: you need to provide the information. Share the details of your use case and ask AI which requirements you may have missed.

> I'm adding search to my music app. A library can hold up to 1 million songs, and results should appear within two seconds. The app runs on home servers with 8 GB of RAM and is reachable only from the local network. What other requirements should I define before we discuss the implementation?

**Rationale**

A working solution is not necessarily an appropriate solution. AI can generate functional code without fully understanding the context or long-term requirements of the software. Researching and evaluating alternatives helps prevent poor architectural decisions, performance issues and unnecessary technical debt, while ensuring that humans remain in control of implementation decisions.

### PLN-02 - Planning for Quality

**Objective**

Keep the software maintainable and avoid breaking existing functionality when adding or changing code.

**Requirement**

Before adding or changing code, developers must evaluate what the change will mean for the software over time, considering questions such as:

- Will the code be maintainable in the future?
- Could it break existing functionality?
- Does similar code already exist, so the change would duplicate it?
- Is the code being changed used by other features?

**Implementation**

During planning, brainstorm with AI before changing any code. Ask it what already exists in your software and what the change could affect. For example, check whether an existing API call already reads the data you need before adding a new one. Don't let AI create a new database table for every new piece of data you want to save: ask which data you already store.

> I need to read the year of a song's album. Is there already an API call to the music server that reads this data? If I need to save new album information, can an existing table store it, or do we really need a new one?

**Rationale**

AI often focuses on the feature described in the prompt and may add new code, API calls or database tables instead of reusing what already exists. Over time, duplicated code and data become harder to maintain, and a change to shared code can break features that seem unrelated.

## Implementation (DO)

### IMP-01 - Human Review of Implementation

**Objective**

Keep developers in control of the decisions AI makes during implementation, without turning them into a bottleneck.

**Requirement**

After AI proposes an implementation, developers must understand the main decisions behind it, including those AI made without being asked, and check that they match the requirements defined in [Planning (PLAN)](#planning-plan).

Developers may choose not to review every line of code, but they must be able to explain how the change works as a whole.

**Implementation**

Challenge AI on the decisions behind its implementation. Ask it to explain its choices, especially those you didn't specify, and compare them with your planned requirements. For example:

- **Data storage.** Is the data saved in a database or a file, and where?
- **Growth over time.** Will the data grow without limit, for example because logs are written to the database and never removed?
- **Size at scale.** How much space will this format use with the largest amount of data you expect?
- **Consistency with the plan.** Did AI reuse existing code, data and configuration as planned, or did it add duplicates, such as constants spread across files instead of a central configuration file?

> Walk me through the decisions you made in this implementation, especially those I didn't ask for. Where is the new data saved, and will it keep growing over time? How much space will it use for a library of 1 million songs? Did you add any code, tables or configuration constants that duplicate what already exists?

**Rationale**

When a request leaves gaps, AI fills them with its own decisions and rarely points them out. These implicit decisions can conflict with the planned requirements and only become visible when the software grows or runs in a different environment.

## Testing (CHECK)

### TST-01 - Operating Systems and Platforms

**Objective**

Ensure that the software keeps working on every operating system and platform it supports.

**Requirement**

Developers must test every change that may affect compatibility on all supported operating systems (such as Linux, Windows, macOS and Android) and platforms (such as amd64 and ARM), as defined in [Planning (PLAN)](#planning-plan) and [Implementation (DO)](#implementation-do).

Developers must run the software and test it by hand, and must run automated tests through continuous integration (CI). AI code inspection must not replace these tests.

**Implementation**

AI code inspection helps you decide what to test, not whether the change works. Ask AI which parts of the change depend on the operating system or platform, such as file paths, native libraries or hardware acceleration, and which of your supported setups they could affect.

> I changed how my music app reads audio files. The app supports Linux, Windows and macOS on amd64 and ARM. Which parts of this change could behave differently on each of them? Suggest the manual tests I should run on each setup and the automated tests to add to my CI workflow.

Then run those tests yourself. For platforms you don't have, use virtual machines, emulators or CI runners.

**Rationale**

AI tends to write code for the environment it is working in, so a change that works on the developer's machine may fail elsewhere. Less used platforms get less attention, and regressions there can go unnoticed until users report them.

### TST-02 - Automated Testing

**Objective**

Catch regressions automatically, even when planning and implementation review miss them.

**Requirement**

Developers must maintain automated tests that cover at least the core functionality of the software, including its main scenarios and edge cases. The tests must call the real functionality and must run automatically on every change.

**Implementation**

Use different kinds of tests for different checks:

- **Unit tests** check individual functions, or at least the core ones.
- **Integration tests** check end to end that everything works together.

For example, if your software retrieves information and sorts the results in a certain way, record the results on test data and check that they stay the same after each change.

When you ask AI to write tests, explain the main scenarios and edge cases, and ask for tests based on real cases. Then check that the tests actually call the real functionality and don't fake it.

> My music app sorts search results by relevance. Write integration tests that run real searches on a small test library and compare the order of the results with a recorded expected order. Cover the main scenarios and edge cases, such as no matches and songs with the same title. Don't replace the search function with a mock: the tests must call the real code.

You can run the tests through CI, for example with a GitHub Actions workflow on every pull request and every merge into the main branch.

**Rationale**

AI may change a shared function used by many features without checking every place that uses it. AI can also write tests that always pass because they never call the real code, which gives a false sense of safety.

### TST-03 - Manual Testing

**Objective**

Find problems that automated tests miss through direct human use of the software.

**Requirement**

Developers must personally walk through all the functionality affected by a change. Manual tests must follow a structured checklist so that they can be repeated, rather than being random.

**Implementation**

Use the walkthrough to cover edge cases and behaviour that are difficult to catch with automated tests. It can also reveal incomplete or flaky automated tests, and other problems no one thought to script.

AI can help you design the checklist. Tell it what changed and which features could be affected, then follow the checklist yourself.

> I changed how playlists are saved in my music app. Draft a manual test checklist that walks through every feature affected by this change, such as creating, editing and playing a playlist. For each step, list what to do and what I should see. Include edge cases, such as an empty playlist or a song deleted from the library while it is in a playlist.

**Rationale**

Automated tests only check what someone thought to script, and when AI writes both the code and the tests, they can share the same blind spots. A person using the software can notice problems that no test was written for.

### TST-04 - Performance, Scalability and Stress Testing

**Objective**

Ensure that the software stays fast and usable as its data and load grow.

**Requirement**

Developers must measure the performance of the software against the targets defined in [Planning (PLAN)](#planning-plan). Tests must use the largest expected amount of data and the expected number of requests per second, and must check what happens when these limits are exceeded. AI estimates must not replace real measurements.

**Implementation**

Focus on what users will notice when the software is used at scale. Common areas to check include:

- **Response time.** Measure how long each API takes to respond, not only whether it returns the right result.
- **Data growth.** Test with the largest amount of data you expect, not only the small dataset on your machine. A query that is instant with a thousand records can take seconds with a million.
- **Online or batch.** Check that operations meant to reply online stay within their target. If one can't, consider running it as a batch job in the background instead.
- **Requests per second.** If an API receives many requests every second, each extra millisecond adds up. Test with the expected load, then above it.

AI can help you generate realistic test data, write load test scripts and spot possible bottlenecks. Run the tests and measure the results yourself.

> My music app has a search API that must respond within two seconds with a library of 1 million songs and handle 20 requests per second. Generate realistic test data at that scale and a load test script that measures response times at 20 and 40 requests per second. Which operations could be too slow to reply online and should run as a batch job instead?

**Rationale**

AI tends to write and check code against small sample data. Code that is fast with a few hundred records can become unusable with millions, and these problems often appear only after release, when real users and real data arrive.

### TST-05 - Security Testing

**Objective**

Reduce the risk of unauthorized access, data exposure and misuse of the software.

**Requirement**

Developers must test the security requirements defined in [Planning (PLAN)](#planning-plan), including where the software runs and who can access it. They must review security findings and fix unacceptable risks before release. AI security reviews must not replace real tests.

**Implementation**

Base your tests on how the software is exposed and who uses it. Common areas to check include:

- **Access control.** Check that each user can reach only what they are allowed to, and that protected APIs reject requests without valid credentials.
- **Input validation.** Send unexpected, malformed or oversized input and check that the software rejects it safely.
- **Secrets.** Check that passwords, tokens and keys are not stored in the code or written to logs.
- **Dependencies.** Check the libraries you use for known vulnerabilities.

AI can help you review code from a security point of view and draft test cases. Tools such as dependency scanners, secret detectors and static analysers can support these checks. Run the tests and review the findings yourself.

> My music app runs on a home server and can be reached from the internet. Only signed-in users can play music, and only the admin can delete songs or manage users. Review this change from a security point of view and draft checks I can run with one admin and two user accounts. Include cases that should be allowed and cases that should be denied, with the expected result for each.

**Rationale**

AI usually focuses on making a feature work and may leave out security checks it wasn't asked for, such as checking who can call an API or validating user input. These gaps don't break the feature, so functional tests rarely catch them.

## Improvement (ACT)

### ACT-01 - Bug Fixing and User Reports

**Objective**

Keep released software reliable for the people who use it by fixing reported bugs properly.

**Requirement**

Developers who publish their software for others must regularly review bug reports and fix confirmed bugs properly.

Before asking AI for a fix, developers must reproduce the bug themselves. After the fix, they must personally verify that the bug is gone by repeating the original steps, and check the affected features as described in [Testing (CHECK)](#testing-check).

AI may write the fix, but developers must remain the ones who verify it.

**Implementation**

Start from the user's report. Follow their steps and confirm that you see the same problem. If you can't reproduce it, ask the reporter for the missing details before changing any code.

Once you can reproduce the bug, give AI the steps, the expected behaviour and the actual behaviour, and ask it to find the cause and propose a fix. Then repeat the original steps yourself and run your tests before closing the issue.

> A user reports that a song added to a playlist disappears after restarting the app. I followed their steps and saw the same result. The song should stay in the playlist after a restart. Find the cause and propose a fix. Then list the steps I can repeat to confirm the fix and the other features that could be affected.

**Rationale**

Once software is shared, other people depend on it, not only its developer. AI can misread a report or fix a symptom instead of the cause, so a fix that looks right may leave the bug in place. Reproducing the bug before and after the fix is the only way to know it is really gone.

### ACT-02 - Issue Template

**Objective**

Help users report bugs with enough detail for developers to reproduce them.

**Requirement**

Developers must provide a bug report template where users file issues. The template must ask for the information needed to reproduce a bug, such as the software version, the environment, the steps to reproduce, and the expected and actual behaviour.

**Implementation**

Add a checklist like this to your bug report template, for example in GitHub Issues or whichever tracker you use. Adapt the questions to how people install and use your software.

- [ ] **Software version.** Enter the version or build number you were using when you saw the bug.
- [ ] **Operating system and platform.** Include the operating system and its version, plus the browser, device or installation method where relevant.
- [ ] **Steps to reproduce.** List each step in order, including any setup or sample data needed. Say if it only happens sometimes.
- [ ] **Expected and actual behaviour.** Describe what you expected and what happened. Include any error message.
- [ ] **Logs or screenshots, if available.** Attach the relevant excerpt or screenshot after removing passwords, access tokens and personal information.

AI can help you draft the template. Tell it which details you need to reproduce a bug yourself.

> I maintain a self-hosted music app. To reproduce a bug, I need the app version, the operating system and browser, and whether the app runs in a container or directly on the host. Draft a short GitHub Issues bug report template with a checklist. Ask for any setup needed, numbered steps, and what the user expected and saw. Include an optional field for a log excerpt with sensitive details removed.

**Rationale**

Incomplete reports lead to follow-up questions and delays. The same steps can give different results across versions and environments, and a bug you can't reproduce is a bug you can't verify as fixed.
