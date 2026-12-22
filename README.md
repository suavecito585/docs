# The 40 Thieves docs

The Mintlify site for The 40 Thieves open-source projects. This repository is the hub: it holds
the site settings (`docs.base.json`) and the landing page, and pulls each project's docs in from
its own repository.

| Project | Source | Published at |
|---|---|---|
| Aetheris | [The-40-Thieves/aetheris-rs · master/docs/guides](https://github.com/The-40-Thieves/aetheris-rs/tree/master/docs/guides) | `/aetheris-rs` |
| Agent Graph | [The-40-Thieves/agent-graph · main/docs](https://github.com/The-40-Thieves/agent-graph/tree/main/docs) | `/agent-graph` |
| Alexandria MCP | [The-40-Thieves/alexandria-mcp · docs-site](https://github.com/The-40-Thieves/alexandria-mcp/tree/docs-site) | `/alexandria-mcp` |
| Audio Forge | [The-40-Thieves/audio-forge · docs-site](https://github.com/The-40-Thieves/audio-forge/tree/docs-site) | `/audio-forge` |
| Caravanserai | [The-40-Thieves/caravanserai · main/docs](https://github.com/The-40-Thieves/caravanserai/tree/main/docs) | `/caravanserai` |
| CodeCalc | [The-40-Thieves/codecalc · docs-site](https://github.com/The-40-Thieves/codecalc/tree/docs-site) | `/codecalc` |
| DeepMind Math DS | [The-40-Thieves/deepmind-math-ds · main/docs](https://github.com/The-40-Thieves/deepmind-math-ds/tree/main/docs) | `/deepmind-math-ds` |
| Own the House | [The-40-Thieves/own-the-house · main/docs](https://github.com/The-40-Thieves/own-the-house/tree/main/docs) | `/own-the-house` |
| Reliquary-TC | [The-40-Thieves/reliquary-tc · docs-site](https://github.com/The-40-Thieves/reliquary-tc/tree/docs-site) | `/reliquary-tc` |
| SoundBoost.ai Toolkit | [The-40-Thieves/Suavecitos-Soundboost.AI-Toolkit · main/docs](https://github.com/The-40-Thieves/Suavecitos-Soundboost.AI-Toolkit/tree/main/docs) | `/suavecitos-soundboost-ai-toolkit` |

## Guides on GitHub

The [directory](https://docs.the40thieves.dev/#repository-guides) links to four repositories
whose instructions already live alongside the code or policy.

- [Homebrew Tap](https://github.com/The-40-Thieves/homebrew-tap#install) maintains install and upgrade commands.
- [Scoop Bucket](https://github.com/The-40-Thieves/scoop-bucket#install) covers installing and updating Agent Graph on Windows x64.
- [.github](https://github.com/The-40-Thieves/.github/blob/main/CONTRIBUTING.md) maintains contribution guidelines and the [security policy](https://github.com/The-40-Thieves/.github/blob/main/SECURITY.md).
- [the40thieves.dev](https://github.com/The-40-Thieves/the40thieves.dev#publishing) explains how to trace publication.

Update those instructions in their repositories. If a file or heading moves, update its link
in `index.mdx` and here. Check each destination and heading on GitHub when reviewing links.
These entries need no synced folder or navigation tab.

## How it works

`.github/workflows/multirepo.yml` runs [`mintlify/multirepo-action`](https://github.com/mintlify/multirepo-action)
every hour and on demand. It copies each child listed in `.github/mintlify-multirepo.yml` into its
destination folder, rewrites the child's links under that path, and generates `docs.json` from
`docs.base.json` with each child's navigation in place of its `sourceRef`. It commits the result to
`main`, and Mintlify deploys it.

Do not edit synced folders or `docs.json` here: the next sync overwrites them. Change a project's
docs in its own repository, and change site settings in `docs.base.json`.

To sync now: Actions → Combine docs → Run workflow, or `gh workflow run multirepo.yml -R suavecito585/docs`.

## Writing a project guide

For a new project, keep the source in its own `docs/` folder on the default branch.
If that folder already contains internal notes, isolate the public site in a subfolder such as
the `docs/guides/` folder in Aetheris. The sync copies the configured folder.
Use [SoundBoost.ai Toolkit](https://github.com/The-40-Thieves/Suavecitos-Soundboost.AI-Toolkit/tree/main/docs) as a worked example.

- Put `docs.json` in the configured source folder. Start with `index.mdx` and `getting-started.mdx`,
  then link to a real first task with an observable result.
- Add task guides, integrations, command reference and troubleshooting as needed.
  Flag file changes, network access, credentials and paid steps before the relevant commands.
- Use root-relative links within the child, such as `/getting-started`. The sync adds the
  destination prefix. Keep that destination aligned with the project's website slug.
- Run `mint validate` and `mint broken-links` from the child docs folder. Check the combined
  preview with `mint dev`, including the directory row, quick link and mobile navigation.

## Add a project

1. In the project's repository, publish a Mintlify site (a folder with `docs.json` and pages) to a
   branch or folder.
2. Add it to `.github/mintlify-multirepo.yml` with a `destination`.
3. Add a tab with `{ "sourceRef": "<owner>/<repo>" }` to `docs.base.json`, and an alphabetical directory row and quick link to `index.mdx`.
