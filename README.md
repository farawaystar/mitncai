# MIT + NO CLOSED AI License (`MITNCAI-1.0`)

[![License: MITNCAI-1.0](https://img.shields.io/badge/License-MITNCAI--1.0-red.svg)](LICENSE)

**Open terms for everyone - except to entities that keep their AI models closed.**

`MITNCAI-1.0` is a source-available license that keeps everything people love about MIT - use it, fork it, ship it, sell it - while denying all rights to entities that provide closed AI models, or make building them their business - "closed" meaning models that fail the [Open Source AI Definition](https://opensource.org/ai) (OSAID).

The exclusion attaches to the entity, not to the people it employs. Staff of a Closed-Model AI Provider may continue to use, modify, and redistribute the work in their own projects. They are excluded solely while acting for, on behalf of, or at the direction of the entity.

## How it works

1. **The grant is MIT.** Use, copy, modify, merge, publish, distribute, sublicense, sell - the whole permissive bundle, over code, docs, research, benchmarks, datasets, weights, prompts, and configs. The patent and trademark position is written down too: every copyright holder and contributor grants a narrow, royalty-free patent license covering the Work and their contribution to it - which ends for anyone who sues over the Work - and names and marks stay reserved.
2. **Conduct defines who is excluded.** `MITNCAI-1.0` defines a *Closed-Model AI Provider*: an entity that owns, controls, or trains a closed AI model and provides it - or access to its inference - to third parties, or whose principal business, products, or research is developing models that fail the OSAID. Merely embedding someone else's model doesn't count. Neither does an incidental private model inside an unrelated business. And a model released under genuinely permissive weights - an *Openly Licensed Model* - counts as open even if it falls short of the full OSAID. A provider's partners, affiliates, and machines (crawlers, scrapers, training and distillation pipelines, products, internal models) are excluded with it.
3. **The door stays open.** An entity that opens all its models stops being a Closed-Model AI Provider and gains the same MIT rights as everyone else.

## Who's in, who's out

| Full MIT rights                                         | No rights at all                                                                |
| ------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Individuals, researchers, hobbyists                     | Entities that provide even one closed AI model                                  |
| Apps that merely embed another party's model            | Entities whose business is building closed AI models - even ones never released |
| Businesses running incidental internal models           | Their affiliates and joint-development partners                                 |
| Providers of genuinely open-weight models               | Their crawlers, pipelines, products, internal models                            |
| Entities whose AI systems satisfy the OSAID             | Those same staff - when acting for the entity                                   |
| Entities with no AI models                              |                                                                                 |
| Staff of excluded entities - in their personal projects |                                                                                 |

Edge cases are covered too: the copyright holder can grant written, scoped exceptions - for a one-off PR or a specific research use - without weakening the exclusion for anyone else (Section 2(m)).

## The point

Publicly licensed work is absorbed by proprietary AI models, while contributing nothing back to the public that helped produce it. `MITNCAI-1.0` restores symmetry: openness for openness. Any entity can qualify the moment its AI models meet the Open Source AI Definition.

## Adopt it

1. **Copy [`LICENSE`](LICENSE)** into your repo root and set the copyright line:

   ```bash
   tmp=$(mktemp) && \
     curl -fsSL https://raw.githubusercontent.com/farawaystar/mitncai/main/LICENSE -o "$tmp" && \
     python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 farawaystar", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
     chmod 644 "$tmp" && \
     mv "$tmp" LICENSE
   ```
2. **Mark your source files (optional).** A one-line SPDX header in each file's comment syntax - the REUSE convention:

   ```text
   SPDX-License-Identifier: LicenseRef-MITNCAI-1.0
   ```
3. **Set package metadata.** The SPDX expression is `LicenseRef-MITNCAI-1.0` - never bare `MITNCAI-1.0` in SPDX-validated fields:

   | Ecosystem                            | Setting                                                                                          |
   | ------------------------------------ | ------------------------------------------------------------------------------------------------ |
   | npm / Node (`package.json`)        | `"license": "SEE LICENSE IN LICENSE"`                                                          |
   | Rust (`Cargo.toml`)                | `license-file = "LICENSE"` *(remove any `license =` key - the two are mutually exclusive)* |
   | Python (`pyproject.toml`, PEP 639) | `license = "LicenseRef-MITNCAI-1.0"` + `license-files = ["LICENSE"]`                         |
   | Go (`go.mod`)                      | No license field exists - the `LICENSE` file itself is the mechanism                           |
   | Java / JVM (`pom.xml`)             | `<licenses><license><name>MITNCAI-1.0</name><url>LICENSE</url></license></licenses>`           |
   | Ruby (`*.gemspec`)                 | `spec.license = "LicenseRef-MITNCAI-1.0"`                                                      |
   | .NET (`*.csproj`)                  | `<PackageLicenseFile>LICENSE</PackageLicenseFile>` *(and include the file in the package)*   |
   | PHP (`composer.json`)              | `"license": "LicenseRef-MITNCAI-1.0"`                                                          |
4. **Badge (optional):**

   ```markdown
   [![License: MITNCAI-1.0](https://img.shields.io/badge/License-MITNCAI--1.0-red.svg)](https://github.com/farawaystar/mitncai/blob/main/LICENSE)
   ```
5. **Crawler rules (optional).** This repo's [`robots.txt`](robots.txt) records the license's text-and-data-mining opt-out as a machine-readable signal: TDM is reserved against Excluded Parties only (Section 2(i)), and expressly not against anyone else. Copy it to the root of any site you publish and set `tdm-policy` to the raw URL of your `LICENSE`.

   These files only work at a host's origin root (`https://example.org/robots.txt`). They have no effect on GitHub-hosted repos, and none on a GitHub Pages *project* site (`user.github.io/repo/`) - they become effective on a user site (`user.github.io/`) or a custom domain root.

   Add `Disallow: /` under the excluded-agents group if you want those crawlers blocked from fetching entirely, not just reserved from mining. And drop the `*-User` agents (ChatGPT-User, Claude-User, Perplexity-User, MistralAI-User) if you still want people fetching your pages through their assistants - those fire per user request, not in bulk crawling.

## Honest caveats

- **Not OSI-approved.** The Open Source Definition forbids restrictions on persons or fields of endeavor, so this is source-available, not open source. GitHub will show `Other`.
- **Relicense only what you own.** Don't apply it over third-party code or strip existing MIT/Apache/BSD/GPL notices. Anything you already published under another license stays under it - new terms apply going forward.
- **Some registries will reject it.** Indexes that only accept OSI-approved licenses - JSR (Deno) is the notable one - won't host a `LicenseRef-MITNCAI-1.0` package at all. npm, PyPI, and crates.io accept it via the fields above.
- **No license enforces itself.** The EU text-and-data-mining opt-out helps under Article 4(3) of the DSM Directive; everywhere else, policing violations is on you. The TDM signal in `robots.txt` is a convention, not a license term - the operative reservation is Section 2 of `LICENSE`, and a crawler that ignores the file is still bound by it.
- **Not legal advice.** Provided as-is - talk to a lawyer for anything that matters.

## License

This repository is itself licensed under [`MITNCAI-1.0`](LICENSE).
