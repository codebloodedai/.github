<p align="center">
  <img src="assets/banner.svg" alt="CodeBloodedAI — small tools, useful experiments, open source" width="100%">
</p>

# CodeBloodedAI

Open-source tools for Claude Code and the Agent Client Protocol (ACP). Each project works independently. Pick the task you want to improve.

## A day in Claude Code

1. **Start with context.** [Claude Codestart](https://github.com/codebloodedai/claude-codestart) builds a Markdown briefing from daily notes, Git and optional GitHub activity.
2. **Find a past decision.** [Claude Cortex](https://github.com/codebloodedai/claude-cortex) indexes project notes locally for semantic search.
3. **Close the session.** [Ops Commands](https://github.com/codebloodedai/claude-code-ops-commands) turns progress into a checkpoint you can review.

## Hand work to another agent

[ACP Pulse](https://github.com/codebloodedai/acp-pulse) tracks activity and pending approvals in a Markdown note. [ACP Relay](https://github.com/codebloodedai/acp-relay) can include selected fields from that note in a handoff with a goal and Git summary. Preview it locally before deciding whether to send it.

## Projects

| Status | Project | What it does |
| --- | --- | --- |
| 🟢 Active | [**claude-codestart**](https://github.com/codebloodedai/claude-codestart) | Ends cold starts for Claude Code sessions. A Bash script builds a Markdown context file your agent loads at session start. |
| 🟢 Active | [**claude-code-ops-commands**](https://github.com/codebloodedai/claude-code-ops-commands) | Reusable commands for checkpoints, daily notes, status and a Markdown vault, run from one terminal session. |
| 🧪 Experimental | [**acp-pulse**](https://github.com/codebloodedai/acp-pulse) | Wraps any ACP agent and keeps a live Markdown note of its activity and pending approvals, so you can watch parallel sessions at a glance. |
| 🧪 Experimental | [**acp-relay**](https://github.com/codebloodedai/acp-relay) | Builds a Markdown handoff checkpoint from your goal, git and acp-pulse, then hands it to a fresh ACP agent. |
| 🧪 Experimental | [**claude-cortex**](https://github.com/codebloodedai/claude-cortex) | Auto-capture and semantic recall for AI coding agents. Shared as-is, no guarantees. |

### What the labels mean

| Status | Meaning |
| --- | --- |
| 🟢 Active | Useful, working, and currently maintained |
| 🧪 Experimental | Interesting idea shared as-is, with no guarantees |
| 📦 Archived | Preserved for reference and no longer maintained |

## Contributing

Issues and PRs are welcome. Read the [contribution guide](https://github.com/codebloodedai/.github/blob/main/CONTRIBUTING.md) first. Security problems go through the [security policy](https://github.com/codebloodedai/.github/blob/main/SECURITY.md), never a public issue.

## License

Unless a repo says otherwise, everything here is MIT licensed.
