# EFX CLI 0.2.0 Release Notes

_The EFX CLI is a command line interface for the EFX Toolkit. It provides an interactive shell and one-shot commands for translating, validating, and visualising eForms notices using EFX._

---

## In this release

EFX CLI 0.2.0 requires Java 21 or later, both to build it and to run it. It uses EFX Toolkit 2.0.0-alpha.10 and eForms Notice Viewer 0.14.0, and therefore supports the EFX 2 language of eForms SDK 2.0.0-alpha.6.

For dynamic rules, newly translated rules pass the complete query string to the external service, and each request is made only once. The format of this call has changed: before you use, in the default mode `phpure`, a Schematron with dynamic rules that was generated with version 0.1.0, translate the rules again with `translate-rules`. With the option `--rules`, the rules are translated automatically. EFX 2 rules of your own must first follow the language changes described in the release notes of eForms SDK 2.0.0-alpha.6.

The `visualise` command displays notices of SDK 2 in the new layout of the Notice Viewer. After upgrading, use `visualise --force` the first time that you display each view again, so that its cached style sheet is rebuilt.

In the output of `extract-dependencies`, the key `codeLists` is renamed to `codelists`. Applications that read this output must use the new key.

The new file INSTALLATION.md describes step by step how to install the EFX CLI.

---

# EFX CLI 0.1.0 Release Notes

_The EFX CLI is a command line interface for the EFX Toolkit. It provides an interactive shell and one-shot commands for translating, validating, and visualising eForms notices using EFX._

---

## Initial release

This is the first release of the EFX CLI. It provides the following commands:

### `validate`

Validates an XML notice against EFX rules by transpiling them to Schematron and running validation. Supports both ph-schematron (`phpure`) and SchXSLT validation modes. Includes a built-in mock API server for testing dynamic rules. Outputs SVRL validation reports with optional label resolution for human-readable messages.

### `visualise`

Renders an XML notice as HTML using EFX view templates from the SDK. Supports language selection and view template overrides. Caches compiled XSL templates for performance.

### `translate-rules`

Transpiles EFX rules files to Schematron output.

### `extract-dependencies`

Extracts field and codelist dependencies from EFX rules files into a dependency graph.

### `config`

Session configuration for the interactive shell. Settings (SDK version, notice path, language, validation mode, etc.) persist for the duration of the session and are automatically updated by command options.

### Interactive shell

The CLI provides an interactive shell with tab completion, command history, syntax highlighting, and auto-suggestions. Session settings are displayed in the right prompt.

---

This version depends on:

- [EFX Toolkit for Java](https://github.com/OP-TED/efx-toolkit-java) version 2.0.0-alpha.6.
- [eForms Notice Viewer](https://github.com/OP-TED/eforms-notice-viewer) version 0.12.0.
