# Compiler Hardening Guides

The OpenSSF Best Practices Working Group maintains two guides for securing C and C++ software.

* The [Compiler Options Hardening Guide for C and C++](Compiler-Options-Hardening-Guide-for-C-and-C++.md) recommends compiler and linker options for GCC and Clang toolchains that help detect problems during development and enable security protections in the resulting binaries.
* The [Compiler Annotations for C and C++](Compiler-Annotations-for-C-and-C++.md) guide is incubating. It describes GCC and Clang attributes that give compilers more information about the code for compile-time analysis and runtime protections.

## Usage in Tools

The Python [compiler options scraper](compiler-options-scraper/README.md) extracts the recommended options tables from the published Compiler Options Hardening Guide and exports them as JSON for use in tools.

## How to Contribute

Check the [open issues](https://github.com/ossf/wg-best-practices-os-developers/issues) for related work or open an issue to discuss your proposal. Submit a pull request following the working group's [contribution guide](../../CONTRIBUTING.md), including the DCO sign-off.

* For compiler and linker options, document new or equivalent options, explain the security benefit and any trade-offs, and list relevant compiler versions, targets, and prerequisites.
* For compiler annotations, document attributes or improve coverage of existing ones. Include the supported compiler versions and a small usage example.
* For either guide, cite relevant compiler documentation and include commands to reproduce examples where practical. Corrections to existing text, examples, and links are welcome.

See the working group's [active SIGs and initiatives](../../README.md#active-sigs-and-initiatives) for the compiler guides' meeting and discussion channels.

### Compiler Options Table Conventions

* Give compiler and dependency versions to patch-level precision in the "Supported Since" column, for example `2.95.3`.
* Put prerequisite options at the end of the "Description" column in a sentence beginning with "Requires". See `-D_FORTIFY_SOURCE=3` in the recommended compiler options table for an example.
