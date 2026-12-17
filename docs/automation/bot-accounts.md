# Bot accounts and commit attribution

Two machine accounts work on AqarCode repositories. Commits they author are attributed to
the account whose verified email matches the commit's author email, so both accounts below
must keep their emails verified or their work shows up as unlinked grey avatars.

| Account | Display name | Author email used in commits | Role |
| --- | --- | --- | --- |
| `instinct-bot` | Instinct Agent | `zpuy82@mail.instinct.com` | Organisation owner, automation and CI |
| `aqarcode` | AqarCode Bot | `aqarcodecompany@gmail.com` | Organisation owner, deploy credentials |

## What makes a commit count as a contribution

- The commit author email must be verified on the account.
- The commit must be on the default branch (`main`) of a repository that is not a fork.
- Pull requests, issues, reviews and comments count as activity, but they do not add a
  repository to the contributor list. Only commits do.
- Third-party review bots (CodeRabbit, CodeAnt AI) appear as contributors only once they
  author a commit that lands on the default branch. A review comment, or a
  `Co-authored-by:` trailer on someone else's commit, is not enough.

## Historical author addresses

`aqarcode` committed as `companyrealestate780@gmail.com` until December 2026. That address must stay
attached to the account as a verified secondary email, or every commit already authored under it
turns into an unlinked grey avatar.

## Known unlinked author emails

These appear in the history as grey, unlinked avatars because no account has them verified:

- `m.ssiad356@gmail.com` (typo of `m.ssaid356@gmail.com`)
- `agent@instinct.com`, `agent@instinct.local`, `bot@instinct.local`
- `dev@aqarcode.com`

Adding an address as a verified secondary email on the right account links its past commits
retroactively.
