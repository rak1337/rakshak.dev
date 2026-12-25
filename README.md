# rakshak.dev

Serves [rakshak.dev](https://rakshak.dev), the home page of Rakshak D S, on GitHub Pages. This repository holds no
source code.

**Live:** [rakshak.dev](https://rakshak.dev), with a mirror at [rak1337.github.io](https://rak1337.github.io)

## Quick start

To publish the latest build straight away, open
[Actions → Publish rakshak.dev](https://github.com/rak1337/rakshak.dev/actions/workflows/publish.yml) and choose
**Run workflow**.

## Features

- Serves rakshak.dev from GitHub Pages, which reaches India from Chennai instead of Marseille.
- Holds only the built site, which every visitor downloads anyway: no source, history or branches of the private
  repository.
- No secrets: the workflow reads only public URLs.

## Usage

The workflow runs when the private repository finishes a release, on demand from the Actions tab, and on a schedule
as a fallback. A manual run always republishes.

## How it works

The site is built privately and served by Cloudflare at `origin.rakshak.dev`. `.github/workflows/publish.yml` reads that
copy's `version.json`. When the build has changed (or the run was started by hand), it downloads every file listed in
`files.txt`, checks that none is empty and that the version matches, deploys them to GitHub Pages, and records the
build in `last-build.txt`.

[rak1337/rak1337.github.io](https://github.com/rak1337/rak1337.github.io) runs the same workflow without a custom
domain, so the same site is also at rak1337.github.io with no redirect, for networks that block rakshak.dev.

Why the site is served from GitHub: [My site was being served to India from Marseille](https://rakshak.dev/writing/served-from-marseille/).

## Development

Change the site in the private repository, not here. Only the workflow and this README are edited by hand.

## Releases and deployment

Every successful run is a deployment to the `github-pages` environment; `last-build.txt` names the build that is live.

## Contributing

This is a deployment target, so it doesn't take pull requests.

## License

The site's content belongs to Rakshak D S and is not licensed for reuse.
