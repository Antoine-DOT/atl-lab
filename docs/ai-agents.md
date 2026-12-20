# AI agents

The lab is administered with AI agents, inside the limits described in the
[security model](security-model.md). The principle: an agent acts, the live
system is checked, and I decide.

## Roles

| Who | Role | In practice |
| --- | --- | --- |
| **Claude Code** | Orchestrates | Plans, writes code, tests, and explains the result to me in plain words |
| **Codex** | Advises | Gives a second opinion and generates images, read-only. It no longer writes code |
| **Me** | Decides | Visual acceptance, production releases and firewall changes need my confirmation |

Every task follows the same loop: need → plan → code → validation →
acceptance → memory.

## A second opinion

Codex used to take small bounded coding tasks. Since December 2026, Claude Code
writes all the code, and Codex is only asked for a second opinion or an image.
Claude writes the brief and brings back the answer. When Codex runs, a
single background wait reports when it is done, instead of polling.

## Checking the result

When an agent says "it's fixed", that is not taken at face value: the live
system is checked, and Prometheus and Grafana keep watching it. A read-only
agent called Observer used to do those checks; nothing relied on it any more,
so it was removed in December 2026.

## Shared memory

Agents start every session from a versioned Obsidian vault: project pages,
machine pages, decisions, runbooks, and a log. After real work (a release, an
infrastructure change), the agent writes a short report and updates the pages
it touched. The next session, with the same agent or another one, picks up
from there instead of starting from zero.

Before acting on a machine, an agent reads that machine's page. When the vault
and the live system disagree, the live system wins and the vault gets fixed.

The structure, scripts and hooks are public:
[second-brain](https://github.com/Antoine-DOT/second-brain).
