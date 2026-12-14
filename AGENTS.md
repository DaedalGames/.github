# DaedalGames/.github

This repository holds the Daedal Games organization profile: GitHub shows `profile/README.md` on https://github.com/DaedalGames.

- `profile/README.md` is rendered from the company's brand canon, the one-liners and the machine's module list the live sites (daedalgames.com and coggs.ai) draw, by the company's site tools, and the same tool checks the published file against the canon. A change is made in the canon and rendered here, never typed into this file, so the profile never says what the sites do not.
- The repository is public, so it links no closed repository.
- Commits follow the Conventional Commits form `hooks/commit-msg` checks; `git config core.hooksPath hooks` turns the hook on locally, and `.github/workflows/commits.yml` runs the same check on every push.
- It carries no release versioning (`git config repokit.release false`): the profile ships by being on `main`.
