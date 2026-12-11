# Lode Integration Guard: permissions, and why

Lode Integration Guard asks for the least access it can work with. This page lists every permission it requests, why, and what Lode keeps. There are two ways to run it, and they differ in where the work happens.

## GitHub App: runs on Lode's server

| Permission | Access | Why it's needed | What Lode keeps |
|---|---|---|---|
| Single file: `package.json`, `requirements.txt`, `pyproject.toml`, `Gemfile`, `go.mod`, `.env.example`, `vercel.json`, `netlify.toml`, `supabase/config.toml` | Read | To see which integrations the repository uses: at a pull request's base and head commits, or, for a branch pushed before its pull request is opened, at the branch's latest commit and the default branch | Nothing |
| Checks | Write | To post Lode's result as a check on the commit, which shows on its pull request. The check is always neutral, so it never blocks a merge | Nothing |
| Metadata | Read (GitHub's default for every app) | To know which repository an event came from | Nothing |

The app does not request access to your code (Contents), issues or pull requests.

**What reaches Lode's server.** GitHub sends Lode's server an event for each check suite. That event includes your repository's name, its owner and details of the latest commit, such as the commit message and the author. The server then reads the nine files above at two points: the commit being checked and the one it is compared with.

- **What it uses:** only the commit ids and those nine files.
- **`.env.example`:** the server receives the whole file but parses only the variable names, the part before `=`.
- **What it keeps:** nothing. Nothing from your repository is stored or logged, and no other request goes to Lode: the app looks up Lode's data on the same server.

## GitHub Action: runs in your own CI

The Action runs on your workflow's runner with your workflow's token.

- **What it reads:** the same nine files in each folder you list, at the base commit and at the checked-out commit.
- **What it writes:** the result, to the job summary.
- **Comments:** if you allow it (`pull-requests: write`), it also posts or updates one pull request comment. Set `comment: false` to keep the result in the job summary only.

**What reaches Lode.** Unless you turn on sharing (below), nothing from your repository is sent. The Action reads Lode's public files over HTTPS (`https://trylode.io/api/...`), using GET requests only. Lode's site logs those reads the way it logs any program reading its public data: the file requested, the time and the type of client (this one says `lode-guard`), with no IP address.

The record files read in one run are the ones for the integrations found. So the list of files read in a single run reflects which integrations a repository uses, even though nothing names the repository.

## Never read or kept

- Any file other than the nine above.
- Your code.

## Sharing (Action only, off unless you turn it on)

Sharing helps Lode count which integrations projects add and remove. It is off by default. The GitHub App never shares; only the Action does, and only when your workflow sets `share: true`.

When it is on, after the result is written the Action sends one request, `POST https://trylode.io/v1/feedback/dependency`, with a 1.5 second time limit. If it fails, nothing else changes. With sharing on, the result's footer says so: "Sharing with Lode is on: the integrations this change added or removed and the platform codes found, as Lode ids, plus a repository code if you set a share salt. Nothing else from this repository is sent or stored." Otherwise the result is the same with sharing on or off.

The body has at most these fields: `repo`, `platforms`, `added`, `removed`.

- **`added` and `removed`:** the integrations this pull request added or removed, as Lode ids only: a Lode record id (for example `resend--vercel`) where the app has a Lode record on a platform found in the files, else the Lode id of the product or company, or a platform code. Only products on Lode's public package list can appear. Lode's server drops anything else and keeps only how many it dropped.
- **`platforms`:** Lode platform codes found in the nine files (for example `vercel`, `supabase`).
- **`repo` (only if you set `share-salt`):** a code made in your runner: a keyed hash (HMAC-SHA256) of your repository's numeric id under your own secret `share-salt`. Use a long random value stored as a GitHub secret (for example the output of `openssl rand -hex 32`, passed as `share-salt: ${{ secrets.LODE_SHARE_SALT }}`), never a value typed into the workflow file, which anyone who can read the repository can see. It lets Lode count a repository once without knowing which one it is, and nobody without the salt, Lode included, can link it to your repository. The salt is never sent. Without `share-salt`, no `repo` field is sent and Lode counts each report on its own.
- **The client:** the request's user agent says `lode-guard`, as for the Action's other requests.

Never sent: the repository's name or owner, file paths, package versions, your code, branch names, commit messages or pull request text. Lode keeps the fields above as its server cleaned them, with the date, the client (`lode-guard`), the access tier, `other_items` (how many entries it dropped) and, like any request to its API, an anonymous daily caller code; no IP address. Turn it off by removing `share: true`.

## Removing it

Uninstall the app from your organisation's or account's GitHub settings, or delete the workflow step. Lode keeps nothing about your repository, so there is nothing to delete. Questions: data@trylode.io. Privacy policy: https://trylode.io/privacy/

## Check it yourself

The code is open.

- **File reads:** in `app/app.mjs` (`readFiles`) and `action/run.mjs` (`filesAtCommit`).
- **Lode data:** the Action reads it in `lib/guard.mjs` (`lodeReader`, GET only). The app looks it up in data its server already holds (`app/bundle-reader.mjs`, passed as the `read` option of `handleEvent`), so it sends no request to Lode.
- **Sharing:** what is sent is built in `lib/guard.mjs` (`shareBody`, `repoCode`) and sent by `shareChange`, called from `action/run.mjs` only when `share` is true.
