# The 40 Thieves docs

The Mintlify site for The 40 Thieves open-source projects. This repository is the hub: it holds
the site settings (`docs.base.json`) and the landing page, and pulls each project's docs in from
its own repository.

| Project | Source | Published at |
|---|---|---|
| Agent Graph | [The-40-Thieves/agent-graph · main/docs](https://github.com/The-40-Thieves/agent-graph/tree/main/docs) | `/agent-graph` |
| Alexandria MCP | [The-40-Thieves/alexandria-mcp · docs-site](https://github.com/The-40-Thieves/alexandria-mcp/tree/docs-site) | `/alexandria-mcp` |
| Audio Forge | [The-40-Thieves/audio-forge · docs-site](https://github.com/The-40-Thieves/audio-forge/tree/docs-site) | `/audio-forge` |
| Caravanserai | [The-40-Thieves/caravanserai · main/docs](https://github.com/The-40-Thieves/caravanserai/tree/main/docs) | `/caravanserai` |
| CodeCalc | [The-40-Thieves/codecalc · docs-site](https://github.com/The-40-Thieves/codecalc/tree/docs-site) | `/codecalc` |
| Own the House | [The-40-Thieves/own-the-house · main/docs](https://github.com/The-40-Thieves/own-the-house/tree/main/docs) | `/own-the-house` |
| Reliquary-TC | [The-40-Thieves/reliquary-tc · docs-site](https://github.com/The-40-Thieves/reliquary-tc/tree/docs-site) | `/reliquary-tc` |

## How it works

`.github/workflows/multirepo.yml` runs [`mintlify/multirepo-action`](https://github.com/mintlify/multirepo-action)
every hour and on demand. It copies each child listed in `.github/mintlify-multirepo.yml` into its
destination folder, rewrites the child's links under that path, and generates `docs.json` from
`docs.base.json` with each child's navigation in place of its `sourceRef`. It commits the result to
`main`, and Mintlify deploys it.

Do not edit synced folders or `docs.json` here: the next sync overwrites them. Change a project's
docs in its own repository, and change site settings in `docs.base.json`.

To sync now: Actions → Combine docs → Run workflow, or `gh workflow run multirepo.yml -R suavecito585/docs`.

## Add a project

1. In the project's repository, publish a Mintlify site (a folder with `docs.json` and pages) to a
   branch or folder.
2. Add it to `.github/mintlify-multirepo.yml` with a `destination`.
3. Add a tab with `{ "sourceRef": "<owner>/<repo>" }` to `docs.base.json`, and an alphabetical directory row and quick link to `index.mdx`.
