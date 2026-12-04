# What can be validated without a model?

`skills-ref validate` checks the skill entry file and parts of its frontmatter. **A pass does not establish that the skill ships the files its instructions require.** The validator reads one file, discards the parsed Markdown body, and returns the frontmatter errors. A missing guide, script, template, or bundled license can therefore produce exactly the same success as a complete skill. [Validator][validator] · [Parser][parser]

## Portable rules versus reference behavior

The [Agent Skills specification][spec] defines the format; the [reference library][readme] describes itself as a demonstration, not a production validator. The implementation links below are pinned to `83021e2`.

| Topic | Portable rule | What the reference actually checks |
| --- | --- | --- |
| Entry file and body | A directory containing `SKILL.md` with YAML frontmatter followed by Markdown instructions. No prescribed headings or body format. The spec's own minimal example stops at the closing delimiter. [Specification][spec] | Reports a missing entry file; looks for `SKILL.md` first but also accepts `skill.md`. Rejects missing opening/closing delimiters, frontmatter its StrictYAML parser rejects, and a non-mapping root. Does not require instructions. [Parser][parser] · [Validator][validator] |
| `name` (required) | 1–64 characters; lowercase alphanumerics and hyphens; no leading, trailing, or consecutive hyphens; must match the enclosing directory. The spec says “unicode” alongside `a-z`, `0-9`. [Specification][spec] | Rejects missing/blank names, uppercase, bad characters, bad hyphens, excess length, and directory mismatch. It trims the name and applies Unicode NFKC before checking length, lowercase, alphanumerics, and the normalized directory name. Not an ASCII-only test: upstream tests accept `技能` and `мой-навык`. [Validator][validator] · [Tests][tests] |
| `description` (required) | 1–1024 characters. Describing both the task and when to use it, with specific keywords, is **recommended**. [Specification][spec] | Rejects a missing, non-string, blank, or overlong description. Does not distinguish `Helps with PDFs.` (the spec's poor example) from useful selection guidance. [Validator][validator] |
| Optional fields | `compatibility`: 1–500 characters if supplied. `license`: license name or reference to a bundled file. `metadata`: string-to-string map. `allowed-tools`: space-separated string; experimental, with host-dependent support. [Specification][spec] | Rejects top-level keys outside the six documented fields. Checks `compatibility` type and maximum but not minimum length. Does not validate `license` or `allowed-tools` values, or enforce the `metadata` map shape; the parser even stringifies values when given a metadata map. [Validator][validator] · [Parser][parser] |
| Files and authoring guidance | Only `SKILL.md` is required by filename. `scripts/`, `references/`, and `assets/` are optional conventions; other files are permitted. For files in the skill, the spec says to use paths relative to the skill root. Keeping references one level deep, the main file under 500 lines, and instructions under 5,000 tokens is authoring guidance, not a frontmatter constraint. [File references][refs] · [Progressive disclosure][disclosure] · [Specification][spec] | No directory traversal, path resolution, reference-depth, line, or token checks. Neither omitting an unused optional directory nor omitting a file the instructions explicitly require triggers an error. [Validator][validator] |

## Representative CLI results

Observed with `skills-ref validate <directory>` built from the [pinned source][cli] with StrictYAML 1.7.3. Each row is a separate change to a passing `pdf-tools/SKILL.md` with `name: pdf-tools`, `description: Extract PDF text. Use for PDF documents.`, and one instruction after the closing `---`. `0` means CLI success, not full conformance.

| Change | Exit | Result |
| --- | --- | --- |
| Omit `SKILL.md` entirely | 1 | `Missing required file: SKILL.md` |
| Change only `name` to `pdf-tool` | 1 | `Directory name 'pdf-tools' must match skill name 'pdf-tool'` |
| Add top-level `version: 1` | 1 | `Unexpected fields in frontmatter: version` |
| Set `description` to `""` or 1,025 `x` characters | 1 | Non-empty string or 1,024-character limit error, respectively. |
| Set `compatibility` to 501 `x` characters, then separately to `""` | 1 / 0 | Enforces the maximum; misses the specified minimum. |
| Set `metadata: not-a-map`, or separately use a block list containing `Read` under `allowed-tools` | 0 | Both wrong shapes pass. Conversely, `metadata: {author: example}` fails (exit 1): the parser rejects flow-style YAML even for a string-to-string map. [Parser][parser] |
| Leave the body empty | 0 | No instruction check. |
| Link `[guide](references/guide.md)`, instruct “Run `scripts/extract.py` with `assets/form.json`”, and set `license: See LICENSE.txt`; ship only `SKILL.md` | 0 | None of the four missing resources is reported. |

**Workbench gap:** Whether a named local input exists **inside the skill as shipped** is a model-free question distinct from format validation. A guide found only elsewhere in the checkout is still absent from the installed skill. The spec illustrates both Markdown links and bare script paths; looking only at Markdown links would miss its own script example. This concerns files promised as bundled inputs, not every path in prose: an output to create, a user-supplied PDF, or a remote URL is not a missing bundled asset. Neither file presence nor valid frontmatter demonstrates that a script works, that the agent selects the right skill, or that its result is useful. [File references][refs] · [Validator][validator]

[spec]: https://agentskills.io/specification
[refs]: https://agentskills.io/specification#file-references
[disclosure]: https://agentskills.io/specification#progressive-disclosure
[validator]: https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/skills-ref/src/skills_ref/validator.py
[parser]: https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/skills-ref/src/skills_ref/parser.py
[tests]: https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/skills-ref/tests/test_validator.py
[cli]: https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/skills-ref/src/skills_ref/cli.py
[readme]: https://github.com/agentskills/agentskills/blob/83021e2be457a9b6679148719c1f6074f0ad975e/skills-ref/README.md
