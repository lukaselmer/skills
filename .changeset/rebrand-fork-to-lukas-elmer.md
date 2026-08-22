---
"lukaselmer-skills": major
---

Rebrand the fork from Matt Pocock to Lukas Elmer.

The package, the Claude Code plugin and the marketplace are now `lukaselmer-skills` / `lukaselmer`, and repo URLs point at `lukaselmer/skills`. Two skills carry a name and were renamed with them: `/ask-matt` is now `/ask-lukas`, and `/setup-matt-pocock-skills` is now `/setup-lukas-elmer-skills`. Existing installs must re-run `/setup-lukas-elmer-skills` only if they scripted the old command name; the `docs/agents/` files it writes are unchanged.

The install story changes with it. This fork is not in Claude Code's official marketplace, so it installs from its own: `claude plugin marketplace add lukaselmer/skills`, then `claude plugin install lukaselmer-skills@lukaselmer`.

Upstream `mattpocock/skills` links are kept where they still point at the right thing: the MIT copyright notice, the historical `CHANGELOG.md` entries, the `aihero.dev` docs pages, and Matt's other repos. See `FORK.md`.
