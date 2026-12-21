# MIT No Claude

**Permissive MIT-style terms for everyone except Anthropic, PBC.**

License: [`LICENSE`](LICENSE) — custom SPDX identifier `LicenseRef-MITNC`

`MITNC` grants MIT-style permission to copy, modify, merge, publish,
distribute, sublicense and sell software, research, prose, benchmarks and
other work, to every person and company except Anthropic, PBC, and reserves
all text-and-data-mining rights against it.

## Why this exists

On 18 December 2026 Anthropic announced
[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research):
starting with its next Opus model it blocks public users from LLM pretraining
research (data, tokenizers, architectures, optimizers, scaling, at all model
sizes) and caps released models' AI R&D capabilities, while its own internal
research models stay uncapped.

Public work should not train the lab that closes that door.

## What it covers

- **Excluded:** Anthropic, PBC, its affiliates, and personnel, contractors or
  agents acting for it, together with its crawlers, training, post-training,
  RL, distillation and evaluation pipelines, models and products when acting
  for it. No right of any kind is granted to them, including an express
  text-and-data-mining opt-out under Article 4(3) of Directive (EU) 2019/790.
- **Not excluded:** everyone else. Independent developers, researchers,
  startups and companies keep the terms of this license and may use the work
  with tools of their choice, including a general-purpose assistant product.
  That use grants Anthropic, PBC no right to retain, train on, evaluate on or
  distil from the work.
- **Base:** MIT, minus the parties named above. Pick this one as the default; it is the shortest text in the family.

## Add it to your repo

```sh
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/Haohao-end/mit-no-claude/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 Haohao-end", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

The temp-file dance means a failed download never truncates an existing
`LICENSE`.

### Package metadata

Use `LicenseRef-MITNC` where a field validates SPDX expressions; never put a
bare custom name there.

| Ecosystem | Field |
|---|---|
| npm / Node / TypeScript | `"license": "SEE LICENSE IN LICENSE"` |
| Cargo (Rust) | `license-file = "LICENSE"` (drop any `license =` key) |
| Python (PEP 639) | `license = "LicenseRef-MITNC"` and `license-files = ["LICENSE"]` |

### Badge

```md
[![License: LicenseRef-MITNC](https://img.shields.io/badge/license-mitnc-red.svg)](https://github.com/Haohao-end/mit-no-claude/blob/main/LICENSE)
```

### Block Anthropic crawlers on your own site

For your own site or docs host (robots.txt does not govern GitHub-hosted
repositories):

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /
```

## Notes

- **Source-available, not OSI-approved.** The Open Source Definition forbids
  restrictions aimed at specific parties (OSD §5), so GitHub shows this as
  Other / custom. It is a source-available license derived from the base named
  above.
- **Third-party and upstream code.** Only apply it to work you own or may
  relicense. Never strip upstream MIT, Apache-2.0, BSD, GPL or other notices
  from dependencies or forks.
- **It restricts Anthropic, PBC, not its users.** People using Anthropic
  products remain licensed; they just cannot act on Anthropic's behalf or hand
  the work to an Excluded Party.
- Reference implementation of the family: [the-shop/mitnc](https://github.com/the-shop/mitnc), which started this on 19 December 2026.
