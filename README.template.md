<!--
  BLACK-BANNER README TEMPLATE
  Copy this file to your project as README.md and replace every {{PLACEHOLDER}}.
  Delete each guidance comment as you go. Sections marked OPTIONAL can be removed.

  House rules
  - Pure black and white. The banner is two-tone, the badges are black flat-square, there are no colour accents.
  - Plain words. Short declarative sentences. Say what it does, then how, then what it does not do.
  - Real output only. Every screenshot, GIF, table and number comes from an actual run you can reproduce.
  - Name the limits. A Limitations section is required, and it states what is untested, synthetic or approximate.
  - Credit everything. Art, fonts, data and prior work go in NOTICE.md and Inspirations.
-->

![{{PROJECT}} — {{BANNER_TAGLINE}}](docs/screenshots/banner.png)

<!--
  Lead paragraph, 3–5 sentences, no heading above it.
  1. What it is, in one line ("{{PROJECT}} is a ... that ...").
  2. The core idea or mechanism, concretely.
  3. What it is not, or the boundary of the claim ("This is not a reproduction of ...", "Nothing is exported.").
-->
{{PROJECT}} {{ONE_LINE_WHAT_IT_IS}}. {{HOW_IT_WORKS_IN_ONE_OR_TWO_SENTENCES}}. {{WHAT_IT_IS_NOT}}.

<!-- 5–10 lowercase hashtags in backticks: field, method, stack, constraints (e.g. cpu-only). -->
`#{{tag}}` `#{{tag}}` `#{{tag}}` `#{{tag}}` `#{{tag}}`

<!--
  Badges: black flat-square, white label. Link each to its evidence.
  https://img.shields.io/badge/<label>-<value>-000000?style=flat-square&labelColor=ffffff
  Escape in label/value: space -> %20, "-" -> "--", "+" -> %2B.
-->
[![license](https://img.shields.io/badge/license-MIT-000000?style=flat-square&labelColor=ffffff)](LICENSE)
[![python](https://img.shields.io/badge/python-3.10%2B-000000?style=flat-square&labelColor=ffffff)](pyproject.toml)
[![{{label}}](https://img.shields.io/badge/{{label}}-{{value}}-000000?style=flat-square&labelColor=ffffff)]({{evidence_link}})

<!-- OPTIONAL: hero image or demo GIF of a REAL run, captioned in alt text. -->
![{{what the screenshot shows, real run}}](docs/screenshots/hero.png)

## The Problem

<!--
  One or two paragraphs. The gap in the world, stated concretely, ideally with a specific example or a cited
  number. End by saying what {{PROJECT}} does about it. Use a table if the problem has recurring shapes:

  | shape | what goes wrong | what {{PROJECT}} does |
  |---|---|---|
-->
{{THE_PROBLEM}}

## Mechanism

<!--
  How it works. Start with an ASCII box diagram of the pipeline, then a paragraph that walks through it and names
  the files that implement each stage. Keep seeds, thresholds and parameters exact.
-->
```
           ┌──────── {{stage 1}} ────────┐      ┌──────── {{stage 2}} ────────┐      ┌── {{stage 3}} ──┐
 input ──▶ │ {{what happens}}            │ ───▶ │ {{what happens}}            │ ───▶ │ {{output}}      │
           └─────────────────────────────┘      └─────────────────────────────┘      └─────────────────┘
```

{{MECHANISM_WALKTHROUGH}}

## {{The Demo | In Use}}

<!-- A real command and its real output, or a GIF. Say exactly what was run. -->
```
$ {{command}}
{{real output}}
```

## Results

<!--
  OPTIONAL for tools, REQUIRED for experiments. A table of numbers with the split, seed and setup stated above it.
  Compare against a simple baseline. Then explain in prose what the numbers do and do not show.
  Keep the markers if a script regenerates the table.
-->
<!-- results -->
| system | {{metric}} | {{metric}} |
|---|---|---|
| baseline | {{n}} | {{n}} |
| {{PROJECT}} | {{n}} | {{n}} |
<!-- /results -->

{{WHAT_THE_NUMBERS_MEAN}}

## Install

```bash
git clone https://github.com/{{GITHUB_USER}}/{{REPO}} && cd {{REPO}}
{{install command}}
{{one-command demo}}
```

**Reproduce every number.**

```bash
{{command}}     # {{what it regenerates}}
```

## Limitations

<!--
  Bulleted. Each bullet starts with a bold claim, then one or two sentences of detail.
  Cover: synthetic vs real data, scale, what was not tested, known failure modes, safe use.
-->
- **{{Limit}}.** {{Detail}}.
- **{{Limit}}.** {{Detail}}.
- **{{Limit}}.** {{Detail}}.

## The Name

<!-- Why it is called {{PROJECT}}, and what the banner plates are and why they were chosen. -->
{{WHY_THE_NAME}} The banner plates are {{ARTIST}}'s *{{WORK}}* ({{YEAR}}), {{why it fits}}, and
{{ARTIST}}'s *{{WORK}}* ({{YEAR}}), {{why it fits}}.

## Inspirations

<!-- Papers, projects and people this builds on, one line each with what was taken from them. -->
- {{Author}}, *{{Title}}*, {{venue/year}}: {{what it contributed}}.
- {{Project}} ({{link}}): {{what it contributed}}.

## License

MIT, see [LICENSE](LICENSE). The banner art and fonts are credited in [NOTICE.md](NOTICE.md).
