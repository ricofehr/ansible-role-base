# ci-lint Specification

## Purpose

How the role is linted in CI: ansible-lint at the production profile, with pinned tools, on the cluster's self-hosted runners, and without depending on Ansible Galaxy being up.

## Requirements

### Requirement: The Ansible lint runs on the cluster runners
The `build` job (check `Ansible Lint`) SHALL run `ansible-lint --offline` from the repository root
at the profile set in `.ansible-lint`, with ansible-core and ansible-lint pinned in
`requirements.txt`, on every push and pull request. Every job of the repository SHALL run on the
cluster's self-hosted runners (`runs-on: yakir`).

#### Scenario: Lint on a pull request
- **WHEN** a pull request is opened or updated
- **THEN** the `Ansible Lint` check runs ansible-lint on a runner of the `yakir` scale set and its
  result decides the check

### Requirement: The Ansible lint does not depend on Galaxy
When Ansible Galaxy fails, the `build` job SHALL install the collections pinned in
`requirements.yml` from their GitHub repositories at pinned commits. It SHALL fail when the
fallback table does not carry the pinned version of a collection, and when an installed version
differs from the pinned one.

#### Scenario: Galaxy is unavailable
- **WHEN** Ansible Galaxy answers with an error while the job installs the collections
- **THEN** the job installs each collection from its GitHub repository at the pinned commit and
  ansible-lint runs and decides the result

#### Scenario: Fallback table out of date
- **WHEN** `requirements.yml` pins a version that the fallback table does not list
- **THEN** the job fails before installing and names the collection and both versions
