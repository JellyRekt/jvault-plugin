# Contributing

This repository is a fork of [VaultUnlocked](https://github.com/TheNewEconomy/VaultUnlocked); see
[FORK.md](FORK.md) for what it is and why it exists. How a change is made here depends on where it
belongs.

## Contribute upstream first

A change that suits upstream goes to
[TheNewEconomy/VaultUnlocked](https://github.com/TheNewEconomy/VaultUnlocked), not here. An accepted
change no longer has to be maintained downstream: the next rebase drops the fork's copy of it. Only
changes upstream would not take belong on this fork.

When contributing upstream:

- Branch from `upstream/master`, never from this fork's `master`, so the pull request carries no
  downstream commits.
- Never include the fork's workflows or documentation (`FORK.md`, this file, the pointer at the top
  of the README). They are fork-only by design.
- Upstream maintainers cannot push to branches of an organization-owned fork, so contribute from a
  personal fork if they need to push to the branch.

The account isolation API itself is not changed here at all. It lives in
[JellyRekt/jvault-api](https://github.com/JellyRekt/jvault-api); this repository only ships it.

## The fork model

`master` is an **ordered patch series** rebased onto an upstream release, not a long-lived branch of
merges:

- `upstream` tracks the upstream release the series sits on (currently `2.21.0`). It is never
  committed to directly.
- `master` is `upstream` plus the downstream commits, each one self-contained and explained by its
  message. `git log upstream..master` is the whole of what the fork changes.
- Tags are immutable. A tag is never moved or re-pointed after it is pushed.

Keep the series small. Every downstream commit is a commit to rebase, review and justify on each
upstream release, so a change that is not needed for account isolation or for publishing a build
does not belong here. Edit as few upstream files as possible, and leave files you are not changing
alone, including the second build file: rebase conflicts are the cost.

### Rebasing onto an upstream release

An upstream release opens a rebase pull request into `upstream-next`, with a range-diff and a CI
result; automating that is
[#6](https://github.com/JellyRekt/jvault-plugin/issues/6). A rebase is never approved or landed
automatically, and the range-diff is what the review reads: it shows how each downstream commit
changed against the new base.

Each upstream release bumps `api.version` for VaultUnlockedAPI, which a downstream commit replaces
with the fork's API. That conflict is expected. The result has to point at a fork API built on the
matching upstream API, so this repository's rebase and
[jvault-api](https://github.com/JellyRekt/jvault-api)'s are reviewed together.

## Commits and pull requests

- Downstream commits use [Conventional Commits](https://www.conventionalcommits.org):
  `type(scope): subject`. Upstream's own commits are left exactly as they are.
- A pull request into `master` or `upstream-next` runs the build, which checks that the jar ships the
  fork's API.
- Build with JDK 17: `mvn --update-snapshots package`.

## License

Contributions are made under the GNU Lesser General Public License, version 3 or later, the license
under which VaultUnlocked is distributed. Upstream's copyright notices stay unchanged; do not add or alter
file headers.
