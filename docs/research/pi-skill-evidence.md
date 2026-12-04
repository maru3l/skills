# What can Pi verify about a skill?

Pi can identify **which file won discovery** and **whether its text entered a turn**. Those are different observations. Neither establishes that the model followed the instructions. This is a reading of the installed `@earendil-works/pi-coding-agent` 1.8.0 docs and implementation; the links below pin the upstream release. No evaluation prompt was run.

## Which copy is available?

At startup Pi scans `<agent-dir>/skills` (normally `~/.pi/agent/skills`), `~/.agents/skills`, and trusted project locations: `.pi/skills` in the working directory and `.agents/skills` from there up to the repository root, if present. Configured paths, packages and explicit `--skill` paths can also contribute. Directories containing `SKILL.md` are skill roots. A declared skill with no usable description is skipped. After edits, use interactive `/reload` or start a fresh process. [Skills](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/skills.md) · [Configuration](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/configuration.md)

For a no-prompt check, start RPC from a neutral working directory with a disposable agent directory and an absolute path to the **installed** file:

```sh
pi --mode rpc --offline --agent-dir "$disposable_agent_dir" --no-session \
  --no-extensions --no-context-files --no-approve --tools read \
  --no-skills --skill "$installed_dir/SKILL.md"
```

Send `{"type":"get_commands"}` (not `prompt`). Find `source: "skill"`, `name: "skill:<name>"` and inspect `sourceInfo.path`, not just the name or scope. Compare its real path to both the installed file and the source checkout; compare content hashes separately if checking freshness. A symlink to source is not an independent copy. This test verifies **explicit path loading**, not everyday auto-discovery: to test discovery, use the intended directory layout and trust settings and omit **both** `--no-skills` and `--skill`. Inspect the winning path again. Different files with the same name produce a first-wins collision (`winnerPath`, `loserPath`); aliases of the same real path can be silently skipped. The SDK loader’s `getSkills()` exposes diagnostics as well as winners. [CLI flags](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/cli.md) · [RPC response](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/rpc-commands.md#get_commands) · [Collision handling](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/src/core/skills.ts#L420-L465) · [Loader interface](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/src/core/resource-loader.ts#L185)

## What counts as selection?

| Observation | What it establishes |
|---|---|
| Name, description and location in the SDK’s `session.systemPrompt` | The skill is advertised, not read. This property can include changes not yet sent. Pi omits `disable-model-invocation: true` skills and needs a reachable `read` or `bash` tool for the skills section. A command listing alone does not establish visibility. [SDK](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/sdk.md) · [Prompt builder](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/src/core/system-prompt.ts#L173-L182) · [Formatter](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/src/core/skills.ts#L364-L390) |
| `/skill:name task` expands into a **user** message containing `<skill name="…" location="…">`, the body, then `task` | Pi read the winning file and injected its instructions; no model-issued `read` is needed. A typed command alone is not proof: an unknown name or read error passes through. `enableSkillCommands` controls interactive discovery, not manual invocation. Use this for a **performance test**, not a **selection test**. [Command expansion](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/src/core/agent-session.ts#L2362-L2388) · [Skills](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/skills.md#understand-how-skills-load) |
| Fresh session, ordinary task that does not name the skill, assistant calls `read` on the winning file and receives its instructions | Positive behavioral evidence of natural loading on **that task**. Match the JSON/RPC `tool_execution_start` path to `tool_execution_end` by `toolCallId`; check `isError: false` **and the returned text**. A read-only tool set makes a negative result interpretable: “no observed load,” not “the model rejected the skill.” With other readers enabled, inspect those too. There is no dedicated selection verdict in the documented event stream; grade the resulting work separately. [JSON/RPC events](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/json.md#tool-execution-events) |
