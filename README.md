# ansible-role-base
An ansible role for some common tasks and installs

## Lint

CI (`.github/workflows/ansible-lint.yml`, check `Ansible Lint`, on the self-hosted `yakir`
runners) runs the same commands as a local run:

```sh
pip install -r requirements.txt
.github/scripts/install-collections.sh   # Galaxy, or GitHub at pinned commits when Galaxy fails
ansible-lint --offline
```

Bumping a collection in `requirements.yml` means bumping its `FALLBACK` line in
`.github/scripts/install-collections.sh` too; every run checks it.
