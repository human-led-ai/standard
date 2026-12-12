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

- [Testing](#testing)
- [TST-01 - Operating Systems and Platforms](#tst-01---operating-systems-and-platforms)


## Testing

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
