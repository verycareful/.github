# Contributing

Bug reports, fixes, features, tests and documentation are welcome. These guidelines
cover every repository of mine that has no `CONTRIBUTING.md` of its own.

Everyone taking part is expected to follow the
[code of conduct](https://github.com/verycareful/.github/blob/main/CODE_OF_CONDUCT.md).

## Licence

Contributions are accepted under the licence of the repository you send them to. By
opening a pull request you agree to that, and you confirm that you have the right to
submit the change. You keep the copyright on what you wrote. There is no separate
agreement to sign.

If a repository's own licence or `CONTRIBUTING.md` sets terms for contributions, those
terms apply instead.

Code copied from another project has to come under a compatible licence, and the pull
request has to say where it came from.

### File headers

Every source file that can hold a comment starts with an SPDX line naming the
repository's licence, and a copyright line. In an MIT repository, for example:

```
# SPDX-License-Identifier: MIT
# Copyright (c) 2026 Sricharan Suresh (github.com/verycareful)
```

Use the file's own comment syntax and the same identifier as the repository's other
files. The year is the year the file is written, and it stays the same when the file is
edited later. If you want credit for a file you wrote, add your own copyright line
beneath these two. A file copied from another project keeps its original header.

## Reporting a bug

Open an issue with the **Bug report** form. One problem per issue. Write the title as
the symptom and where it shows, and put the version in the body.

Do not open a public issue for a security problem. The repository's **Security** tab
says how to report one privately.

## Requesting a feature

Open an issue with the **Feature request** form. Start from the problem: what you were
trying to do, and what stopped you. A proposed design is optional.

## Sending a change

1. Fork the repository and branch from its default branch. Name the branch for the
   change: `fix/login-crash`, `feat/csv-sort`.
2. A bug fix can go straight to a pull request. For a feature, open an issue first, so
   that the design is agreed before you do the work.
3. Add or update tests if the repository has them, and run the checks its README or CI
   workflow lists.
4. Open the pull request. Say what changed and why, and link the issue.

Leave version numbers and `CHANGELOG.md` alone: I update them at the release.

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/),
for example `fix(parser): handle empty input`.

## AI tools

AI-generated code and other AI-assisted contributions are welcome, on these terms:

- **A person is the author.** You are the author of what you submit and you answer for
  it, including the parts an AI tool wrote: that it works, that you have the right to
  submit it, and any question that comes up in review. I advise against listing an AI
  tool as a co-author, because it blurs who is responsible, but it is not prohibited.
  Listing one does not move any of that responsibility off you.
- **A person makes the creative decisions.** What to build, how it is designed and
  which trade-offs to accept are your choices. A tool may suggest options and write the
  code for the one you chose.
