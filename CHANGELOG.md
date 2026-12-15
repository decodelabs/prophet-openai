# Changelog

All notable changes to this project will be documented in this file.<br>
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

### Unreleased
--

---

### [v0.4.1](https://github.com/decodelabs/prophet-openai/commits/v0.4.1) - 15th December 2026

- Updated `openai-php/client` requirement to `^0.22`
- Changed default fallback model from `gpt-4o-mini` to `gpt-6-luna`
- Targeted PHP 8.5 in static analysis
- Updated Effigy config

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.4.0...v0.4.1)

---

### [v0.4.0](https://github.com/decodelabs/prophet-openai/commits/v0.4.0) - 29th April 2026

- Rebuilt the adapter around one OpenAI Responses execution path
- Removed assistant, thread, and conversation strategy orchestration
- Simplified model selection to runtime override or level-based defaults
- Normalized text and JSON output into Prophet `GenerationResult`
- Ensured JSON-mode Responses requests include an explicit JSON instruction in input content
- Updated the package to target Prophet `v0.6`
- Improved doc comment headers
- Added AGENTS.md
- Integrated Chorus dev dependency
- Simplified CI workflow

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.3.0...v0.4.0)

---

### [v0.3.0](https://github.com/decodelabs/prophet-openai/commits/v0.3.0) - 21st August 2025

- Updated Prophet to v0.5
- Upgraded OpenAI API to v0.15

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.2.7...v0.3.0)

---

### [v0.2.7](https://github.com/decodelabs/prophet-openai/commits/v0.2.7) - 6th June 2025

- Upgraded Exceptional to v0.6
- Removed Carbon v2 option

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.2.6...v0.2.7)

---

### [v0.2.6](https://github.com/decodelabs/prophet-openai/commits/v0.2.6) - 15th February 2025

- Upgraded PHPStan to v2
- Updated dependencies
- Tidied boolean logic
- Fixed Exceptional syntax
- Added PHP8.4 to CI workflow
- Made PHP8.4 minimum version

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.2.5...v0.2.6)

---

### [v0.2.5](https://github.com/decodelabs/prophet-openai/commits/v0.2.5) - 21st August 2024

- Converted consts to protected PascalCase

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.2.4...v0.2.5)

---

### [v0.2.4](https://github.com/decodelabs/prophet-openai/commits/v0.2.4) - 19th July 2024

- Added Json response support
- Updated dependency versions

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.2.3...v0.2.4)

---

### [v0.2.3](https://github.com/decodelabs/prophet-openai/commits/v0.2.3) - 5th July 2024

- Catch not-found errors in delete methods

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.2.2...v0.2.3)

---

### [v0.2.2](https://github.com/decodelabs/prophet-openai/commits/v0.2.2) - 11th June 2024

- Updated OpenAI API
- Update start date on Thread refresh
- Fixed expiry date in Thread refresh

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.2.1...v0.2.2)

---

### [v0.2.1](https://github.com/decodelabs/prophet-openai/commits/v0.2.1) - 22nd May 2024

- Added support for Prophet v0.4

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.2.0...v0.2.1)

---

### [v0.2.0](https://github.com/decodelabs/prophet-openai/commits/v0.2.0) - 21st May 2024

- Updated to support Prophet v0.3
- Implemented Message model structure

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.1.1...v0.2.0)

---

### [v0.1.1](https://github.com/decodelabs/prophet-openai/commits/v0.1.1) - 15th May 2024

- Support Prophet v0.2 features
- Updated dependency list

[Full list of changes](https://github.com/decodelabs/prophet-openai/compare/v0.1.0...v0.1.1)

---

### [v0.1.0](https://github.com/decodelabs/prophet-openai/commits/v0.1.0) - 25th April 2024

- Built initial implementation
