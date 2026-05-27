---
description: Live SDB postcommit table — only SDB* instances with a real CL number, sorted release ↓ then instance
---

You are pulling a **live** snapshot from the Salesforce postcommit environments portal
(<https://portal.prod.ci.sfdc.net/environments/postcommit>) via the CTT MCP backend.

## Steps

1. Call `mcp__plugin_full-stack_vmcp-full-stack__ctt_list_instances` with **no filters**
   so you get every instance type (functional, performance, dev, stage, 1p_*).
2. The tool result is large and is auto-persisted to a file — read that file with the
   `Read` tool, then `json.loads` the inner `text` field to get the `instances` array.
   Do not try to inline the full result.
3. Filter:
   - `instance` must start with `SDB` (case-insensitive).
   - `changelist` must be a non-empty all-digits string. Drop empty values, drop
     `ERR - Empty changelist`, drop anything non-numeric.
4. Sort by `release` numeric DESC, then `instance` ASC, then `full_name` ASC for
   tiebreaks (some short names like `SDB14`, `SDB27` legitimately appear under
   multiple `instance_type`s — keep both rows, distinguished by `full_name`).
5. Render exactly these columns, in this order:

   `# | instance | instance_type | release | changelist | status | deployed_time | full_name`

   - Header labels in the rendered table: `# | instance | type | release | changelist | status | deployed | full_name`.
   - The `#` column is a 1-based ordinal matching the post-sort row order. Right-align
     it (use `| ---: |` in the markdown separator for that column).
   - Do **not** include author, deploy_type, or access_type columns.
6. Above the table, one short line: `# SDB instances with a CL — N rows · sorted by release ↓ then instance`.
7. Below the table, one short line with the per-release count breakdown
   (e.g. `Release breakdown: 264 → 27 · 262 → 28 · 260 → 15`). Note if any rows
   are not `ACTIVE` — otherwise stay silent on status.

## Output discipline

- No preamble, no "I'll now…", no methodology recap. Just the heading, the table,
  and the one-line breakdown.
- Always render **every** matching row. No truncation.
- If the MCP call fails with auth/connectivity errors, say exactly that and stop —
  don't fabricate a table from memory or from a previously cached result.
