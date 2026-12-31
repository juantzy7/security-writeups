# Jinja2 double-render in tutorial generation (Arcade)

- **Severity:** Low, hardening (vendor assessment; originally reported High 8.0)
- **Vulnerability Type:** Server-side template injection via double render, CWE-1336
- **Platform:** Direct disclosure
- **Program:** Arcade Security Research Program
- **Bounty:** No reward, confirmed and fixed
- **Key Takeaway:** A reviewer merging configuration data is reviewing data, not code. Rendering that data twice silently promotes it into executed Python on the sync machine.

Researcher: Juwan. Reported 2026-12-29 to Arcade security under their Security Research Program. Confirmed and fixed by Arcade, rated low-severity hardening. Published with vendor permission after the fix merged.

## What happened

In ArcadeAI/agent-templates, tutorial generation rendered agent configuration values twice with Jinja2. A value containing template syntax was written literally by the first render and evaluated by the second, reaching Python internals. A config value of `{{7*7}}` produced `49` in the generated tutorial, and a payload calling `os.popen('id')` printed the command output into TUTORIAL.md through the sync entry point.

The sync process runs on a maintainer machine and holds the arcade-agents organisation token and an SSH key, so code execution there could read those values and write them into the commit the sync pushes.

## The honest limit

Only Arcade employees can merge a config or run the sync. An outside contributor can propose a config, but it cannot reach the sync machine unless an employee accepts it. That merge gate is why Arcade rated this low-severity hardening rather than a high-severity vulnerability, and that assessment is fair. The lesson is the data-to-code boundary: a reviewer merging a configuration JSON is reviewing data, not code, and the double render silently promoted that data into executed Python.

## Fix

Arcade changed tutorial generation to insert configuration values as plain text instead of evaluating them in a second render.

## Timeline

- 2026-12-29: reported privately to Arcade security.
- 2026-12-30: confirmed, fix written and merged, publication allowed.
