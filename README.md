# claude-sdb

A Claude Code slash command that pulls a **live** snapshot of all Salesforce postcommit SDB environments — only those starting with `SDB` and with a real changelist number — sorted by release ↓ then instance.

Same data as <https://portal.prod.ci.sfdc.net/environments/postcommit>, but as a markdown table you can paste anywhere.

## Install

```bash
/plugin install git@git.soma.salesforce.com:eyosef/claude-sdb.git
```

Then in any Claude Code session:

```bash
/sdb
```

## Prerequisite

This command calls `mcp__plugin_full-stack_vmcp-full-stack__ctt_list_instances`, so the recipient needs the **`full-stack` MCP plugin** enabled in their Claude Code setup. Without it, `/sdb` fails with a tool-not-found error.

## Output shape

```
# SDB instances with a CL — N rows · sorted by release ↓ then instance

| # | instance | type | release | changelist | status | deployed | full_name |
| ---: | --- | --- | --- | --- | --- | --- | --- |
| 1 | SDB1 | falcon_performance | 264 | 57949747 | ACTIVE | 20 hours ago | perf1-useast2.core1.sdb1 |
| 2 | SDB101S | falcon_functional | 264 | 57956405 | ACTIVE | 13 hours ago | test1-uswest2.core4.sdb101s |
…
Release breakdown: 264 → 27 · 262 → 29 · 260 → 14
```

## Customizing

Edit `commands/sdb.md` — it's the entire skill. Filter logic, sort order, columns, and output format are all described there in plain English; Claude reads it on each invocation.
