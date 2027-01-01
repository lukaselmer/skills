# Fork notes

This repo is a fork of [mattpocock/skills](https://github.com/mattpocock/skills), maintained by Lukas Elmer.

## Thank you

The skills here are Matt Pocock's work. He wrote them, published them, and kept iterating on them in the open; this fork only renames them and adds on top. Thank you, Matt.

## What was renamed

The fork carries a rebrand so the two installs do not collide on a machine that has both. Applied everywhere except where noted:

| Upstream | This fork |
| --- | --- |
| `Matt Pocock` (as the author/owner) | `Lukas Elmer` |
| `mattpocock-skills` (package, plugin, changeset headers) | `lukaselmer-skills` |
| `mattpocock/skills` (repo and skills.sh URLs) | `lukaselmer/skills` |
| `mattpocock` (marketplace name in `.claude-plugin/marketplace.json`) | `lukaselmer` |
| `skills/engineering/ask-matt/`, `/ask-matt` | `skills/engineering/ask-lukas/`, `/ask-lukas` |
| `skills/engineering/setup-matt-pocock-skills/`, `/setup-matt-pocock-skills` | `skills/engineering/setup-lukas-elmer-skills/`, `/setup-lukas-elmer-skills` |
| `docs/engineering/ask-matt.md` | `docs/engineering/ask-lukas.md` |
| `docs/engineering/setup-matt-pocock-skills.md` | `docs/engineering/setup-lukas-elmer-skills.md` |

Deliberately **not** renamed:

- **`LICENSE`.** The MIT notice requires Matt's copyright line to be retained. A second line records this fork's modifications.
- **`https://aihero.dev/...` URLs**, including `skills-ask-matt` and `skills-setup-matt-pocock-skills`. Those are Matt's published pages and still resolve; the fork has nothing to point at instead.
- **Historical `CHANGELOG.md` entries.** They link upstream commits and PRs that exist only in `mattpocock/skills`. Only the heading (the package name) was changed.
- **Links to Matt's other repos**, such as `mattpocock/dictionary-of-ai-coding` and `mattpocock/course-video-manager`.

## Install story

Upstream's plugin is in Claude Code's official marketplace; this fork's is not. So the documented route here is the self-hosted marketplace that `.claude-plugin/marketplace.json` declares:

```bash
claude plugin marketplace add lukaselmer/skills
claude plugin install lukaselmer-skills@lukaselmer
```

That reverses upstream's framing, where `marketplace.json` is only a fallback. Expect [.agents/install-block.md](./.agents/install-block.md), the `README.md` install section, and [.agents/adr/0002-ship-as-a-claude-code-plugin.md](./.agents/adr/0002-ship-as-a-claude-code-plugin.md) to conflict on rebase whenever upstream touches the install wording; keep this fork's version of the claim and take upstream's edits around it.

## Rebasing onto upstream

```bash
git remote add upstream https://github.com/mattpocock/skills.git   # once
git fetch upstream
git rebase upstream/main
```

Conflicts will cluster in the renamed paths and in the files that name the package or the repo. Resolve by keeping upstream's *content* and re-applying the mapping in the table above. Three cases need a human eye:

- **New upstream skills.** They arrive with no rename applied, which is correct: only the two skills in the table carry a name.
- **New upstream `CHANGELOG.md` entries.** Keep their `mattpocock/skills` links; only the heading is ours.
- **New upstream changesets.** They arrive headed `"mattpocock-skills"`, which breaks `changeset version`. Rename the header and the skills in the table; keep the issue links. `npx changeset status` confirms.

After a rebase, re-run `scripts/link-skills.sh` and `claude plugin validate . --strict`.
