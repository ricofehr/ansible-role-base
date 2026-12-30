## Why

The `Ansible Lint` check runs `ansible/ansible-lint-action@v6.16.0` on a GitHub-hosted runner. The
action installs the collections of `requirements.yml` from Ansible Galaxy, and Galaxy has answered
`503 Service Unavailable` for days: the lint never runs, and a real lint failure would look the same
as the outage. Every pipeline of this repository is also meant to run on the cluster's own runners.

## What Changes

- The `build` job (check `Ansible Lint`) no longer uses the action. It installs ansible-core and
  ansible-lint pinned in a new `requirements.txt`, installs the collections of `requirements.yml`
  into a gitignored `collections/` directory, and runs `ansible-lint --offline` from the repository
  root, the same command as a local run.
- Collections come from Galaxy first. When Galaxy fails, each collection is installed from its
  GitHub repository at the commit of its release tag, pinned in a new
  `.github/scripts/install-collections.sh`. Every run checks that this fallback table carries the
  pinned versions, and that the installed versions equal the pins.
- `ansible.posix` moves from 1.5.1 to 1.5.2: the upstream `1.5.1` tag's `galaxy.yml` still says
  1.5.0, so no commit provides a source install of 1.5.1. 1.5.2 is the next patch release.
- A root `ansible.cfg` sets `collections_path = ./collections` so ansible-lint finds them. It is
  read only when Ansible runs from this directory, so playbooks that use the role are unaffected.
- Every job of the repository runs on `runs-on: yakir` (`build`, and the jobs of the new archive
  workflow). `.github/actionlint.yaml` declares the `yakir` label.
- OpenSpec is initialised, and `.github/workflows/openspec-archive.yml` archives complete changes
  after a merge.

## Capabilities

### New Capabilities
- `ci-lint`: how the repository's Ansible lint runs in CI, where it runs, and its independence
  from Galaxy.

### Modified Capabilities

## Impact

- Branch: `ci/lint-without-galaxy`
- Files: `.github/workflows/ansible-lint.yml`, `.github/workflows/openspec-archive.yml` (new),
  `.github/scripts/install-collections.sh` (new), `.github/actionlint.yaml` (new),
  `requirements.txt` (new), `requirements.yml`, `ansible.cfg` (new), `.gitignore` (new),
  `openspec/` (new).
- No change to the role's tasks, defaults or vars. PR title type `ci`: no release.
- Needs this repository's `yakir` runner scale set (live) and the `OPENSPEC_ARCHIVE_TOKEN` secret for
  the archive workflow.
