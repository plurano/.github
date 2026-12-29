<!-- markdownlint-disable MD013 MD033 MD036 MD041 -->
<div align="center">

  <picture>
    <source media="(max-width: 540px)" srcset="plurano-phone.png">
    <img src="plurano-wide.png" alt="Plurano: shared libraries and frameworks of one family" width="100%">
  </picture>

Plurano provides shared libraries, frameworks and repository templates for the [Tekmora](https://github.com/tekmora) and [Vidiko](https://github.com/vidiko) projects and other developers.

[![Amussis release](https://img.shields.io/github/v/release/plurano/amussis?sort=semver&filter=v*&label=Amussis)](https://github.com/plurano/amussis/releases)
[![Amussis checks](https://github.com/plurano/amussis/actions/workflows/ci.yml/badge.svg)](https://github.com/plurano/amussis/actions/workflows/ci.yml)
[![Licence](https://img.shields.io/badge/Licence-EUPL--1.2-3b82f6?style=for-the-badge&labelColor=111a35)](https://github.com/plurano/.github/blob/main/LICENSE)

  [Start here](#start-here) · [Projects](#projects) · [Tekmora](https://github.com/tekmora) · [Vidiko](https://github.com/vidiko) · [Community Discord](https://discord.gg/xrNmh56vb7)

</div>

**Status:** `golusoris`, `goenvoy`, `sveltesentio`, `amussis`, `cistula`,
`peritia` and `template-native-gpu` have releases today; the other
repositories are in development without a release yet, and the Go binding for
`saeptum` is only planned.

## Start here

- Assemble a Go service from optional modules: [golusoris](https://github.com/plurano/golusoris)
- Call media, metadata and download APIs from Go: [goenvoy](https://github.com/plurano/goenvoy)
- Build a SvelteKit application from npm packages: [sveltesentio](https://github.com/plurano/sveltesentio)

## Projects

- [**golusoris**](https://github.com/plurano/golusoris) ([docs](https://plurano.github.io/golusoris/)) · *released*<br>
  Go framework of optional modules.

- [**goenvoy**](https://github.com/plurano/goenvoy) ([docs](https://plurano.github.io/goenvoy/)) · *released*<br>
  Go clients for media, metadata and download APIs.

- [**sveltesentio**](https://github.com/plurano/sveltesentio) ([docs](https://plurano.github.io/sveltesentio/)) · *released*<br>
  SvelteKit packages on npm.

- [**amussis**](https://github.com/plurano/amussis) ([docs](https://plurano.github.io/amussis/)) · *released*<br>
  Rust crates with a Go binding; decision engine.

- [**cistula**](https://github.com/plurano/cistula) ([docs](https://plurano.github.io/cistula/)) · *released*<br>
  Shared Python helpers.

- [**saeptum**](https://github.com/plurano/saeptum) ([docs](https://plurano.github.io/saeptum/)) · *in development*<br>
  Rust library for job sandboxes with fixed bounds, at an early stage; Go binding planned.

- [**tornus**](https://github.com/plurano/tornus) ([docs](https://plurano.github.io/tornus/)) · *in development*<br>
  Rust checks for CAD inputs.

- [**pertica**](https://github.com/plurano/pertica) ([docs](https://plurano.github.io/pertica/)) · *in development*<br>
  Go library that recomputes only the changed part of a dependency graph.

- [**horistes**](https://github.com/plurano/horistes) ([docs](https://plurano.github.io/horistes/)) · *in development*<br>
  Shared CI workflows and templates.

- [**peritia**](https://github.com/plurano/peritia) ([docs](https://plurano.github.io/peritia/)) · *released*<br>
  Agent skills with upstream attribution and licence details.

- [**template-native-gpu**](https://github.com/plurano/template-native-gpu) ([docs](https://plurano.github.io/template-native-gpu/)) · *released*<br>
  Template to start a C or C++ project.

- [**lineamentum**](https://github.com/plurano/lineamentum) ([docs](https://plurano.github.io/lineamentum/)) · *in development*<br>
  Shared colours, typefaces and picture sizes.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'ui-sans-serif, Segoe UI, Helvetica, Arial, sans-serif', 'fontSize': '15px', 'primaryColor': '#111a35', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#3b82f6', 'lineColor': '#3b82f6', 'edgeLabelBackground': '#111a35', 'tertiaryColor': '#0b1020'}}}%%
flowchart TD
  ci["horistes<br/>CI workflows"]:::decide
  libraries["Libraries<br/>golusoris · goenvoy<br/>sveltesentio · cistula<br/>pertica · saeptum · tornus<br/>amussis (Rust and Go)"]:::step
  starters["template-native-gpu<br/>project template<br/>peritia<br/>agent skills"]:::step
  apps["Applications<br/>Tekmora, Vidiko, others"]:::input
  ci -->|CI workflows| libraries
  ci -->|CI workflows| starters
  libraries -->|used by| apps
  classDef input fill:#0b1020,stroke:#06b6d4,stroke-width:2px,color:#e2e8f0
  classDef step fill:#111a35,stroke:#3b82f6,stroke-width:2px,color:#e2e8f0
  classDef decide fill:#111a35,stroke:#8b5cf6,stroke-width:2px,color:#e2e8f0
```

<details>
<summary>Names and pronunciation</summary>

Plurano (plu-RAH-no) comes from Latin *plures*, many.

| Project | Origin and pronunciation |
| --- | --- |
| [amussis](https://github.com/plurano/amussis) | Latin *amussis*, the mason's levelling board, ah-MOOS-sis |
| [tornus](https://github.com/plurano/tornus) | Latin *tornus*, a lathe, TOR-noos |
| [saeptum](https://github.com/plurano/saeptum) | Latin *saeptum*, an enclosure, SYEP-tum |
| [cistula](https://github.com/plurano/cistula) | Latin *cistula*, a small chest for tools, KIS-tu-la |
| [pertica](https://github.com/plurano/pertica) | Latin *pertica*, the measuring rod of the Roman land surveyors, PER-ti-ka |
| [horistes](https://github.com/plurano/horistes) | Greek *horistes*, the boundary commissioner, ho-RIS-tees |
| [peritia](https://github.com/plurano/peritia) | Latin *peritia*, expertise, PEH-ree-tee-ah |
| [lineamentum](https://github.com/plurano/lineamentum) | Latin *lineamentum*, an outline, lin-ee-ah-MEN-tum |

</details>

## Contribute

Follow each repository's contributing guide, or the defaults here:
[code of conduct](https://github.com/plurano/.github/blob/main/CODE_OF_CONDUCT.md),
[contributing guide](https://github.com/plurano/.github/blob/main/CONTRIBUTING.md)
and [security policy](https://github.com/plurano/.github/blob/main/SECURITY.md).

## Support

Open questions, ideas and defects as issues in the relevant repository. Send
security reports through a private advisory per its security policy.

You can sponsor the maintainer's work in any amount on
[GitHub Sponsors](https://github.com/sponsors/lusoris),
[Ko-fi](https://ko-fi.com/lusoris) or
[Patreon](https://www.patreon.com/Lusoris). Sponsors receive thanks;
sponsorship buys no support or priority.

## Licence

This profile, the shared community files and most Plurano repositories carry
the European Union Public Licence 1.2
([EUPL-1.2](https://github.com/plurano/.github/blob/main/LICENSE)). `goenvoy`
carries the [MIT License](https://github.com/plurano/goenvoy/blob/main/LICENSE).
The licence files of each repository are decisive, and any part from upstream
or bundled in a shipped file keeps its own licence.

[![HISS-21](https://img.shields.io/badge/Standards-HISS--21-06b6d4?style=for-the-badge&logo=nasa&labelColor=111a35)](https://github.com/plurano/.github/blob/main/AGENTS.md)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-8b5cf6?style=for-the-badge&logo=githubsponsors&logoColor=white&labelColor=111a35)](https://github.com/sponsors/lusoris)
[![Ko-fi](https://img.shields.io/badge/Support-Ko--fi-8b5cf6?style=for-the-badge&logo=kofi&logoColor=white&labelColor=111a35)](https://ko-fi.com/lusoris)
