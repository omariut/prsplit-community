<p align="center"><img src="logo.png" width="72" alt="prsplit logo"></p>

# prsplit — feedback and issues

[prsplit](https://prsplit.duckdns.org) is a GitHub App that splits a big pull request into small, stacked PRs. Comment `/split` on a PR, look at the plan, then comment `/split apply`.

This repo is where you report problems and share ideas. The app's code is not here.

## How to help

| You want to… | Do this |
|---|---|
| Report something broken | [Open a bug report](../../issues/new?template=bug.yml) |
| Tell us a split looked wrong | [Report a bad split](../../issues/new?template=bad-split.yml) |
| Ask for a feature | [Request a feature](../../issues/new?template=feature.yml) |
| Ask a question or share how you use it | [Start a discussion](../../discussions) |

Please don't paste private code. A link to the PR (if it's public) or a short description is enough.

## Commands

| Comment on a PR | What happens |
|---|---|
| `/split` | Suggest how to split the PR |
| `/split apply` | Open the suggested PRs as a stack |
| `/split cancel` | Forget the suggestion |
| `/split undo` | Close the PRs and delete the branches prsplit created |
| `/split help` | Show the commands |

## Get started

1. [Install prsplit on GitHub](https://github.com/apps/prsplit)
2. Sign in at [prsplit.duckdns.org](https://prsplit.duckdns.org) — free for 10 PRs
3. Comment `/split` on any open PR

## Security

Found a security problem? Please don't open a public issue. Use [private vulnerability reporting](../../security/advisories/new) instead.

- [Privacy](https://prsplit.duckdns.org/privacy.html) · [Terms](https://prsplit.duckdns.org/terms.html)
