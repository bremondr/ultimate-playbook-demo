# Ultimate Playbook demo

The demo team for [Ultimate Playbook](https://bremondr.github.io/ultimate-playbook/), an app for animated ultimate frisbee plays and drills.

The app follows this repo by default, so every visitor sees its drills and its practice plan without a GitHub account or token. They show in the drill list tagged **Demo** and are read-only: **Edit a copy** in the app makes your own copy. You can also open it on purpose with `#team=demo` at the end of the app's address.

## What is in it

One file per drill in `drills/`, one file per practice plan in `plans/`, in the format the app writes when a team publishes (see "Team playbooks" in the app's README).

| File | What it is |
| --- | --- |
| `drills/cmwrz1eq5ghc8.json` | Angel |
| `drills/cmwqwh9cdhv51.json` | Angel - over |
| `drills/cmwz5zvf1sg59.json` | ladder (continuation) |
| `drills/cmwthbx7na14j.json` | Iso (5) |
| `drills/cmwz65ntxpsoi.json` | Vertical stack: under & deep (copy) |
| `plans/demo-practice.json` | A 90-minute practice: warm-up, the five drills, a water break and a scrimmage |

The drills are copies of the Sunset team's drills (`bremondr/ultimate-playbook-sunset`), with the same ids. A plan refers to drills in this repo as `here:<drill id>`.

## The index

Readers without a token would otherwise ask the GitHub API for the list of files, which allows only 60 requests an hour per address. To avoid that, the repo keeps an index, `git-store-index.json`: the list of every drill and plan file with its version. The app reads it, and the files themselves, from raw.githubusercontent.com, which makes no API requests.

The index is rebuilt by a GitHub Actions workflow on every push that changes `drills/` or `plans/`, so publishing from the app keeps it up to date. Nobody needs to edit it by hand. The workflow and its script are copies of the ones in [web-kit's git-store-kit](https://github.com/bremondr/web-kit/tree/main/git-store-kit); update them from there.

## Changing the demo

Edit the drills in the app with a token for this repo and publish them, or edit the files here. Keep the ids: the app's links and the plan refer to them.
