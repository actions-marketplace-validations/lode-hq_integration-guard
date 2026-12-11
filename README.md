# Lode Integration Guard

A free check that runs on pull requests. When a change adds or removes an integration (Stripe, Resend, Clerk, Supabase and more), it shows Lode's published facts for it on the platforms the repository uses:

- the price as Lode recorded it;
- the platform plan needed;
- how many limitations are documented;
- objects that more than one app writes into the same platform.

Each line links to its Lode record, with the date the record was last verified.

It is quiet on every other pull request, and it never blocks a merge.

It reads 9 config files and, unless you turn on sharing in the Action, stores nothing about your repository. See [PERMISSIONS.md](PERMISSIONS.md) for what reaches Lode with each way of running it.

## Two ways to run it

- **GitHub App** (one click, no workflow to edit): [install Lode Integration Guard](https://github.com/apps/lode-integration-guard) and choose the repositories. It requests read access to the 9 named files only, plus checks, and posts its result as a neutral check on the pull request.
- **GitHub Action** (runs in your own CI; for monorepos, or if your organisation doesn't install apps). Needs Node 18 or later on the runner, which GitHub-hosted runners have. Add this workflow:

```yaml
on: pull_request
permissions:
  contents: read
  pull-requests: write   # only needed for the comment
jobs:
  lode:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: lode-hq/integration-guard@v0
        with:
          dirs: "."            # comma-separated folders for monorepos, e.g. "apps/web,apps/api"
          comment: "true"      # "false" keeps the result in the job summary only
          share: "false"       # "true" sends Lode which integrations changed (Lode ids only); see PERMISSIONS.md
```

**Sharing (optional, Action only).** With `share: "true"`, the Action also sends Lode the Lode ids of the integrations the pull request added or removed, and platform codes; never names, paths, versions or code. It is off by default; with it on, the result's footer says what was shared. Add `share-salt: ${{ secrets.LODE_SHARE_SALT }}` to also send a repository code that only you can link to your repository, so Lode can count a repository once; without it no repository code is sent. Make the salt a long random secret stored as a GitHub secret (for example `openssl rand -hex 32`), never a value typed into the workflow file. Details in [PERMISSIONS.md](PERMISSIONS.md#sharing-action-only-off-unless-you-turn-it-on).

## How it decides what is an integration

Package names, `.env.example` variable prefixes and config files are matched with Lode's public list of official SDK names (`https://trylode.io/api/stack-signals.json`). Ordinary libraries (react, lodash) are never on it.

## Known limits

- **App, opening a pull request:** a branch pushed before its pull request was opened (the usual order) is compared with the default branch, so a pull request into another branch is compared with the default branch too. Branches without a pull request are checked the same way; the result stays quiet unless an integration changes.
- **App, forks:** pull requests from forks aren't checked.
- **App, moved base branch:** the app compares with the base branch as it is now. If that branch has gained an integration since the pull request's branch was cut, the integration can show as removed.
- **Unreadable `package.json`:** if `package.json` can't be read as JSON (for example during a merge conflict), it isn't compared, and the report says so.

## What it looks like

When a pull request adds Resend to a project that already uses Stripe on Vercel, the comment (or job summary) lists Resend's Lode records: the price as recorded, the platform plan needed, the number of documented limitations, and a link to each record with its last-verified date (DD-MM-YYYY). Where Lode has no record for an app on a platform, it says so: that means not documented by Lode, not unsupported.

## Source

This repository is published from Lode's main repository, where the code and its tests live. `lib/vendor/lode.mjs` is a copy of the script from Lode's Integration Check skill ([lode-hq/lode-mcp](https://github.com/lode-hq/lode-mcp)), so the guard, the skill and Lode's MCP server give the same answers. Issues and pull requests are welcome here.

## Licence

MIT. See [LICENSE](LICENSE).
