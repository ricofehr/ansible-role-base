## Context

The repository is a single Ansible role with `requirements.yml` pinning `community.general` 7.0.1
and `ansible.posix` 1.5.1, linted at profile `production` by `ansible-lint-action@v6.16.0` on
`ubuntu-latest`. Galaxy returns 503. The cluster runners use GitHub's stock runner image: git, curl
and sudo, no python3.

## Goals / Non-Goals

**Goals:** a green check means ansible-lint ran and passed; Galaxy outages don't turn it red; CI and
local runs use one command; every job on `yakir`.

**Non-Goals:** changing the role; caching collections between runs; vendoring collections; running
molecule in CI.

## Decisions

- **Run the tools directly instead of the action.** `pip install -r requirements.txt`
  (ansible-core 2.22.1, ansible-lint 26.11.1) gives CI and a local venv the same pair. Python 3.13
  comes from `actions/setup-python` pinned by SHA.
- **Collections in `collections/`, found through a root `ansible.cfg`.** Gitignored, so
  ansible-lint does not lint them. `ansible.cfg` is only read from the current directory, so
  consumers of the role do not see it. Alternative kept out: `ANSIBLE_COLLECTIONS_PATH` in the
  workflow, which a local run would have to repeat.
- **Fallback by commit SHA, not by tag.** Tags can move; `git+https://…,<sha>` cannot. The table
  (`name version commit`) lives in the install script and is checked against `requirements.yml` on
  every run, so a stale line fails even while Galaxy is up.
- **Installed version read from `collections/ansible_collections/<ns>/<name>/MANIFEST.json`**, not
  from `ansible-galaxy collection list`, which also searches other paths.
- **Pins captured once** (`PINS="$(pinned_collections)"`), so a parse error of `requirements.yml`
  fails under `set -e` instead of feeding an empty loop that passes.
- **`ansible.posix` 1.5.2.** The `1.5.1` release tag carries `version: 1.5.0` in `galaxy.yml`, so a
  source install reports 1.5.0 and the version check would always fail. 1.5.2 is the smallest bump
  whose tag matches. The role uses only `ansible.posix.sysctl`.
- **Galaxy first, `--timeout 30`.** Galaxy stays the primary source; the timeout keeps a hanging
  Galaxy from holding the runner.

## Risks / Trade-offs

- [GitHub down as well] → the job fails red, which is right: nothing was linted.
- [Source tree differs from the Galaxy artifact] → ansible-lint reads only metadata and module
  argspecs; the version check guards the version.
- [pip resolves unpinned transitive dependencies] → same as the action; the direct tools are pinned.
- [`ansible.posix` bump] → patch release, same module; consumers that install the role's
  requirements get 1.5.2 instead of 1.5.1.

## Follow-ups

- **Tag commits checked on every run.** The version column alone does not prove the commit; `git ls-remote --tags` of `refs/tags/<version>` (and its peeled `^{}` line) must equal the fallback commit, so a mistyped commit fails on every run instead of at the next Galaxy outage. It costs one request per collection to GitHub, which the fallback needs anyway.
- **Dependabot.** Weekly updates for GitHub Actions, the pip-pinned lint tools and every other supported manifest; Galaxy collections have no Dependabot ecosystem, so they stay manual (with their fallback line).
- **Unreachable GitHub is reported as such.** The tag lookup retries twice (5 s, 10 s); when GitHub still cannot be reached, the error says so instead of reporting the tag as missing.
