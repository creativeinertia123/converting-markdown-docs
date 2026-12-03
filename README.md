# converting-markdown-docs

A Kimi Code / Claude Code skill for turning a Markdown file into PDF, Word (`.docx`), or standalone HTML on Windows, including sources that contain Mermaid diagrams and Chinese text.

The point of the skill is to keep an agent from rediscovering the same four traps every time:

- pandoc ignores `PATHEXT` on Windows, so the filter must be named `mermaid-filter.cmd`
- mermaid-filter needs an explicit Chrome path or it tries to download a 500 MB Chromium
- typst's PDF template wants a dict for margin, so `-V margin=2.5cm` fails
- `-N` double-numbers headings that already carry manual numbers

## Contents

| File | What it holds |
| --- | --- |
| `SKILL.md` | The skill itself: seven hard rules, the three commands, verification steps, a 14-row error table |
| `references/troubleshooting.md` | Verbatim error text, every mermaid-filter environment variable, typst template variables, `--reference-doc` notes |

## Requirements

Already installed on the machine this skill was written for; listed so the dependency chain is explicit.

- pandoc 3.14
- typst 0.15.1 (used as `--pdf-engine`)
- mermaid-filter 1.4.7, which pulls in mermaid-cli 10.9.1 and puppeteer 19
- a local Chrome, pointed at by `PUPPETEER_EXECUTABLE_PATH`

## Install

Copy the folder into the skills directory the agent reads:

```
~/.agents/skills/converting-markdown-docs/
```

`SKILL.md` has to sit at the root of that folder. The `name` and `description` fields in its front matter are what the agent matches on.

## Usage

Once installed, ask for the conversion and the agent picks the skill up. Invoking the commands by hand looks like this:

```bash
export PUPPETEER_EXECUTABLE_PATH="C:/Program Files/Google/Chrome/Application/chrome.exe"
export MERMAID_FILTER_PUPPETEER_CONFIG="$HOME/.mermaid/puppeteer-config.json"

pandoc in.md -d mmd -o out.pdf --pdf-engine=typst --toc \
  -V papersize=a4 -M margin.x=2.5cm -M margin.y=2.5cm \
  -V fontsize=11pt -V mainfont="Microsoft YaHei" -N
pandoc in.md -d mmd -o out.docx --toc
pandoc in.md -d mmd -o out.html -s --toc --embed-resources
```

`-d mmd` is a pandoc default file at `%APPDATA%\pandoc\defaults\mmd.yaml` that lists `mermaid-filter.cmd`. Without it, pass `-F mermaid-filter.cmd` explicitly.

## Note

The commands and paths in `SKILL.md` are written against one specific Windows machine. Porting it elsewhere means changing the Chrome path, the pandoc defaults path, and the CJK font name.
