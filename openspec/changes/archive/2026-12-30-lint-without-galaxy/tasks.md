## 1. Collections without Galaxy

- [x] 1.1 Add `.github/scripts/install-collections.sh`: fallback table `name version commit` checked against `requirements.yml`, Galaxy install into `collections/` with a timeout, fallback to `git+https://github.com/ansible-collections/<name>.git,<sha>` (`--no-deps`), then compare each `MANIFEST.json` version with the pin
- [x] 1.2 Bump `ansible.posix` to 1.5.2 (the 1.5.1 tag's `galaxy.yml` says 1.5.0); add `ansible.cfg` (`collections_path`) and `.gitignore` (`/collections/`)
- [x] 1.3 Check the script locally with Galaxy down: the fallback installs both pinned versions; a pin changed in a scratch copy fails before installing; a broken `requirements.yml` fails; shellcheck clean

## 2. Workflow on yakir

- [x] 2.1 Add `requirements.txt` (ansible-core 2.22.1, ansible-lint 26.11.1)
- [x] 2.2 Rewrite `.github/workflows/ansible-lint.yml` (job `build`, name `Ansible Lint`): `runs-on: yakir`, timeout, `permissions: contents: read`, checkout and setup-python pinned by SHA, pip install, the install script, `ansible-lint --offline`
- [x] 2.3 Add `.github/actionlint.yaml` declaring the `yakir` label; actionlint clean
- [x] 2.4 Local run: `ansible-lint --offline` passes at profile `production` with no change to the role

## 3. OpenSpec

- [x] 3.1 `openspec init --tools claude,opencode,antigravity`; copy `openspec-archive.yml` verbatim

## 4. Live check

- [x] 4.1 On the PR: `Ansible Lint` runs on a `yakir` runner pod and passes while Galaxy is down (the log shows the fallback path) Done: on PR #1, both runs passed on `yakir-ansible-role-base` runner pods (e.g. `yakir-ansible-role-base-runner-njggw`); the log shows Galaxy's 503, the GitHub fallback and profile `production` passing.

## 5. Follow-ups asked during review

- [x] 5.1 Check on every run that each fallback commit is the commit its release tag points to (`git ls-remote`, annotated tags peeled); a mistyped commit fails at once. Verified locally: the real table passes, a commit with one changed character fails naming both commits
- [x] 5.2 Add `.github/dependabot.yml` (weekly, minor/patch grouped per ecosystem) for every manifest Dependabot supports; list the uncovered pins in its header. Validated with `check-jsonschema --builtin-schema vendor.dependabot`
- [x] 5.3 Retry the tag lookup twice and report an unreachable GitHub separately from a wrong tag. Verified: with github.com redirected to an invalid host, every collection fails with "could not reach GitHub"; the real table passes
