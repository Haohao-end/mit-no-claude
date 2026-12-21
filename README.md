# MIT No Claude

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![SPDX: LicenseRef-MITNC-1.0](https://img.shields.io/badge/SPDX-LicenseRef--MITNC--1.0-blue.svg)](LICENSE)

**MIT-style permissions for independent developers, with an explicit exclusion of Anthropic, PBC and other parties defined in the license.**

This repository provides the MIT + NO CLAUDE license (MITNC-1.0), adoption instructions, and guidance on its limitations.

Based on [the-shop/mitnc](https://github.com/the-shop/mitnc).

## Principles

- Permit independent developers to use, modify, distribute, and commercialize covered work.
- Exclude Anthropic, PBC and the other parties defined in Section 2.
- Expressly reserve rights against the excluded parties, including for text and data mining.
- Preserve the exclusion when covered work is redistributed.
- Clearly distinguish MITNC-1.0 from the standard MIT license.

## License

The canonical license text is in [LICENSE](LICENSE).

| Property | Value |
| --- | --- |
| Name | MIT + NO CLAUDE |
| Version | MITNC-1.0 |
| SPDX custom reference | `LicenseRef-MITNC-1.0` |
| License type | Source-available |
| OSI-approved | No |
| Commercial use by permitted parties | Yes |
| Modification and redistribution | Yes, subject to license terms |
| Anthropic exclusion | Yes, as defined in Section 2 |
| Attribution and notices | Required |
| Warranty | Disclaimed |

The exclusion is defined by the license text, not by the short name or README.

## What the exclusion means

Section 2 excludes Anthropic, PBC, its defined affiliates, personnel acting on its behalf, and specified systems to the extent described in the license.

The license reserves rights against excluded parties for copying, crawling, indexing, model training, evaluation, modification, redistribution, and other uses.

Independent third-party developers are not categorically excluded merely because they use an AI-assisted development tool. However, Section 2(c)'s pass-through restriction remains relevant when work is supplied to a service.

**Use of Claude by independent developers is not universally guaranteed to be permitted.** Whether a workflow is compatible depends on the operative license language and applicable service terms. In particular, transmitting covered material to an excluded party may raise questions under Section 2(c).

The legal enforceability of these restrictions has not been established merely by publishing this license.

## Adoption

Use this license only for material that you own or are authorized to relicense.

### 1. Add the license

Copy [LICENSE](LICENSE) into your repository.

Replace:

`Copyright (c) 2026 Haohao-end`

with the correct year and copyright holder.

Do not change the operative conditions while continuing to identify a modified license as the same version.

### 2. Add a README notice

```markdown
Licensed under MITNC-1.0 (MIT + NO CLAUDE).

SPDX reference: LicenseRef-MITNC-1.0

See [LICENSE](LICENSE) for the complete terms.
```

### 3. Update package metadata

**JavaScript / npm**

```json
{
  "license": "SEE LICENSE IN LICENSE"
}
```

**Rust / Cargo**

```toml
license-file = "LICENSE"
```

Remove a conflicting `license` field when using `license-file`.

**Python / pyproject.toml (PEP 639)**

```toml
license = "LicenseRef-MITNC-1.0"
license-files = ["LICENSE"]
```

Check compatibility with your actual build backend and packaging tooling.

### 4. Use the correct SPDX reference

```text
SPDX-License-Identifier: LicenseRef-MITNC-1.0
```

`LicenseRef-MITNC-1.0` is a syntactically valid custom SPDX reference. It does not mean MITNC-1.0 is included in the official SPDX License List.

A package manager or scanner may require additional configuration to recognize custom licenses.

## Important limitations

### Not the standard MIT license

MITNC-1.0 imposes restrictions absent from MIT.

Do not set package metadata to `MIT` merely to obtain a recognized license badge.

### Not OSI Open Source

Because it excludes particular parties, MITNC-1.0 does not meet the Open Source Definition's nondiscrimination requirement.

Describe it as **source-available**, not OSI-approved open source.

### Third-party material

Do not relicense third-party code, dependencies, model weights, datasets, documentation, or contributions without the necessary rights.

Existing copyright notices and upstream license obligations must be preserved.

A MITNC-1.0 project may contain components governed by other licenses. Its root license does not automatically replace those licenses.

### Existing MIT releases

Previously published material under MIT may remain usable under the rights already granted.

Changing a repository's license does not necessarily withdraw prior grants or retroactively relicense third-party copies.

### Text and data mining

MITNC-1.0 contains an express reservation directed at excluded parties.

Whether it satisfies a particular jurisdiction's opt-out requirements, including machine-readability requirements, depends on the applicable law and implementation.

### Automated crawlers

A repository license is not a technical access-control mechanism.

Website operators may additionally configure robots.txt or access controls for systems they administer.

A robots.txt directive does not guarantee compliance, prevent access to public GitHub repositories, or establish enforceability by itself.

## Documentation

- [Adoption and compliance checklist](docs/ADOPTION.md)
- [Frequently asked questions](docs/FAQ.md)
- [Upstream MITNC project](https://github.com/the-shop/mitnc)
- [SPDX specification](https://spdx.github.io/spdx-spec/latest/annexes/spdx-license-expressions/)
- [Open Source Definition](https://opensource.org/osd)

## Attribution

MITNC-1.0 was introduced by [The Shop](https://github.com/the-shop/mitnc).

This repository preserves the upstream license conditions and provides additional adoption documentation.

Copyright attribution in an adopted LICENSE file should identify the actual rights holder.

## Disclaimer

The material is provided for informational purposes and is not legal advice. Consider qualified legal review before relying on MITNC-1.0 for commercially significant licensing decisions.
