## Quick Start

```bash
git submodule init
git submodule update --recursive --remote
```

### Prerequisites

- Node.js 20 or higher
- npm (comes with Node.js)

### Installation

```bash
npm install
```

### Local Development

```bash
npm start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

### Build

```bash
npm run build
```

### Build Errors

If you encounter build errors:

```bash
npm run clear  # Clear Docusaurus cache
npm install    # Reinstall dependencies
npm run build  # Try building again
```

## How docs are published

The site is Docusaurus, built from the Markdown in `docs/`. The pages come from the `docs/` folder of three projects,
tracked as submodules in `projects/`: [ferrum](https://github.com/rubycdp/ferrum),
[cuprite](https://github.com/rubycdp/cuprite) and [vessel](https://github.com/rubycdp/vessel).

Docs follow releases, not every commit to a project's `main`. `.github/workflows/sync.yml` runs daily:

1. For each project it looks up the latest GitHub release.
2. If the submodule in `projects/<name>` already includes that release, the project is skipped.
3. Otherwise it checks the submodule out at the release tag and runs `rake sync_docs` (deletes the project's
   `docs/<name>/*.md`, then copies `projects/<name>/docs/*.md`).
4. It commits the docs with the submodule bump to `master`, e.g. `docs(ferrum): sync docs for v1.1.0`, and triggers
   `deploy.yml`, which builds the site and publishes it to GitHub Pages.

If nothing changed, the sync exits without a commit or deploy. Deploy is triggered explicitly because pushes made with
`GITHUB_TOKEN` don't trigger other workflows.

### Manual sync

Run it from the Actions tab (Sync docs), or:

```bash
gh workflow run sync.yml -f project=ferrum               # the latest release
gh workflow run sync.yml -f project=ferrum -f ref=main   # docs fixes between releases
```

`ref` can be a tag, a branch or a commit. After a sync from `main`, the daily run skips the project until a new
release is out, then moves it to that release. To redeploy without syncing, run the `Deploy to GitHub Pages` workflow.

### Adding a project

1. Add the submodule and a `projects` entry in the `Rakefile`.
2. Add the project to `PROJECTS` and the choices in `.github/workflows/sync.yml`.

### Reminders

- **Up to a day of lag.** A release shows up after the next daily run. Run the sync by hand to publish it sooner.
- **Releases from a stable branch.** If the site was synced from `main` and a patch release is cut from another
  branch, the daily run moves the docs to that release and drops fixes that exist only on `main`.
- **No release, no docs.** A project with docs but no release containing them stays at the submodule commit recorded
  here until it is released or synced by hand.
- **Don't edit `docs/<project>/*.md` here.** The next sync overwrites it. Fix it in the project repo.
  `_category_.json` files are kept and are edited here.
- **Default branch is `master`.** The workflows push to and deploy from it.
