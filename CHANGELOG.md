# Changelog


## 3.1.4

### Other

* Build(deps): bump semver from 2.12.0 to 3.1.3 in /tests/resources/sut. [dependabot[bot]]

  Bumps [semver](https://github.com/python-semver/python-semver) from 2.12.0 to 3.1.3.
  - [Release notes](https://github.com/python-semver/python-semver/releases)
  - [Changelog](https://github.com/python-semver/python-semver/blob/master/CHANGELOG.rst)
  - [Commits](https://github.com/python-semver/python-semver/compare/2.12.0...3.1.3)

  ---
  updated-dependencies:
  - dependency-name: semver
    dependency-version: 3.1.3
    dependency-type: direct:production
  ...

* Build(deps): bump pypa/gh-action-pypi-publish from 1.14.2 to 1.14.3. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.14.2 to 1.14.3.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/dc37677b2e1c63e2034f94d8a5b11f265b73ba33...7245906fb61fa33a13554f9d5fb856fe61758086)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-version: 1.14.3
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...

* Fix(ci): skip change log and gitflow workflows for dependabot. [Ben Dalling]


## 3.1.4 (2026-10-17)

### Fix

* Bump the pytest-bdd version from 8 to 9. [Ben Dalling]

* Bump SUT image from debian:11 to 13. [Ben Dalling]

### Other

* Build(deps): bump pypa/gh-action-pypi-publish from 1.14.1 to 1.14.2. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.14.1 to 1.14.2.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/ba38be9e461d3875417946c167d0b5f3d385a247...dc37677b2e1c63e2034f94d8a5b11f265b73ba33)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-version: 1.14.2
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...

* Build(deps): bump actions/setup-python from 6 to 7. [dependabot[bot]]

  Bumps [actions/setup-python](https://github.com/actions/setup-python) from 6 to 7.
  - [Release notes](https://github.com/actions/setup-python/releases)
  - [Commits](https://github.com/actions/setup-python/compare/v6...v7)

  ---
  updated-dependencies:
  - dependency-name: actions/setup-python
    dependency-version: '7'
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...

* Build(deps): bump pypa/gh-action-pypi-publish from 1.14.0 to 1.14.1. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.14.0 to 1.14.1.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/cef221092ed1bacb1cc03d23a2d87d1d172e277b...ba38be9e461d3875417946c167d0b5f3d385a247)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-version: 1.14.1
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...

* Build(deps): bump ghcr.io/devcontainers/features/docker-in-docker. [dependabot[bot]]

  Bumps ghcr.io/devcontainers/features/docker-in-docker from 2.17.0 to 4.0.0.

  ---
  updated-dependencies:
  - dependency-name: ghcr.io/devcontainers/features/docker-in-docker
    dependency-version: 4.0.0
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...

* Build(deps): bump actions/checkout from 6 to 7. [dependabot[bot]]

  Bumps [actions/checkout](https://github.com/actions/checkout) from 6 to 7.
  - [Release notes](https://github.com/actions/checkout/releases)
  - [Changelog](https://github.com/actions/checkout/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/actions/checkout/compare/v6...v7)

  ---
  updated-dependencies:
  - dependency-name: actions/checkout
    dependency-version: '7'
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...


## 3.1.3 (2026-04-23)

### Other

* Build(ci): more refactoring of Python packages. [Ben Dalling]

* Ci: remove the "latest" workflow. [Ben Dalling]

* Build(deps): bump pypa/gh-action-pypi-publish from 1.13.0 to 1.14.0. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.13.0 to 1.14.0.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/ed0c53931b1dc9bd32cbe73a98c7f6766f8a527e...cef221092ed1bacb1cc03d23a2d87d1d172e277b)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-version: 1.14.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...

* Build: migrate to pyproject.toml, drop setup.py/setup.cfg. [Ben Dalling]

  Modernise packaging to PEP 517:
  - Replace setup.py with pyproject.toml
  - Move flake8/pytest/coverage config into pyproject
  - Remove VERSION env dependency and import-time version resolution
  - Use dynamic version from package
  - Update build/setuptools

  Fixes isolated build failures with python -m build.


## 3.1.2 (2026-01-12)

### Fix

* CVE-2025-66471. [Ben Dalling]

* Resolve CVE-2024-6345. [Ben Dalling]

### Other

* Ci: remove Code Climate steps in CI. [Ben Dalling]

* Build(deps): bump actions/setup-python from 5 to 6. [dependabot[bot]]

  Bumps [actions/setup-python](https://github.com/actions/setup-python) from 5 to 6.
  - [Release notes](https://github.com/actions/setup-python/releases)
  - [Commits](https://github.com/actions/setup-python/compare/v5...v6)

  ---
  updated-dependencies:
  - dependency-name: actions/setup-python
    dependency-version: '6'
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...

* Build(deps): bump github/codeql-action from 3 to 4. [dependabot[bot]]

  Bumps [github/codeql-action](https://github.com/github/codeql-action) from 3 to 4.
  - [Release notes](https://github.com/github/codeql-action/releases)
  - [Changelog](https://github.com/github/codeql-action/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/github/codeql-action/compare/v3...v4)

  ---
  updated-dependencies:
  - dependency-name: github/codeql-action
    dependency-version: '4'
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...

* Build(deps): bump actions/checkout from 4 to 6. [dependabot[bot]]

  Bumps [actions/checkout](https://github.com/actions/checkout) from 4 to 6.
  - [Release notes](https://github.com/actions/checkout/releases)
  - [Changelog](https://github.com/actions/checkout/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/actions/checkout/compare/v4...v6)

  ---
  updated-dependencies:
  - dependency-name: actions/checkout
    dependency-version: '6'
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...

* Build(deps): bump pypa/gh-action-pypi-publish from 1.12.4 to 1.13.0. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.12.4 to 1.13.0.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/76f52bc884231f62b9a034ebfe128415bbaabdfc...ed0c53931b1dc9bd32cbe73a98c7f6766f8a527e)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-version: 1.13.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...

* Build(deps): bump urllib3 from 2.4.0 to 2.5.0. [dependabot[bot]]

  Bumps [urllib3](https://github.com/urllib3/urllib3) from 2.4.0 to 2.5.0.
  - [Release notes](https://github.com/urllib3/urllib3/releases)
  - [Changelog](https://github.com/urllib3/urllib3/blob/main/CHANGES.rst)
  - [Commits](https://github.com/urllib3/urllib3/compare/2.4.0...2.5.0)

  ---
  updated-dependencies:
  - dependency-name: urllib3
    dependency-version: 2.5.0
    dependency-type: direct:production
  ...

* Build(deps): bump pypa/gh-action-pypi-publish from 1.12.3 to 1.12.4. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.12.3 to 1.12.4.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/67339c736fd9354cd4f8cb0b744f2b82a74b5c70...76f52bc884231f62b9a034ebfe128415bbaabdfc)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...


## 3.1.1 (2024-12-18)

### Fix

* Successful testing against PyTest 8. [Ben Dalling]

### Other

* Build(deps): bump pypa/gh-action-pypi-publish from 1.10.3 to 1.12.3. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.10.3 to 1.12.3.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/f7600683efdcb7656dec5b29656edb7bc586e597...67339c736fd9354cd4f8cb0b744f2b82a74b5c70)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...

* Build(deps): bump pypa/gh-action-pypi-publish from 1.10.1 to 1.10.3. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.10.1 to 1.10.3.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/0ab0b79471669eb3a4d647e625009c62f9f3b241...f7600683efdcb7656dec5b29656edb7bc586e597)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...

* Build(deps): bump pypa/gh-action-pypi-publish from 1.9.0 to 1.10.1. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.9.0 to 1.10.1.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/ec4db0b4ddc65acdf4bff5fa45ac92d78b56bdf0...0ab0b79471669eb3a4d647e625009c62f9f3b241)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...


## 3.1.0 (2024-08-24)

### New

* Add ability to check that Pip and system packages have been patched. [Ben Dalling]

### Other

* Build(deps): bump paambaati/codeclimate-action from 8.0.0 to 9.0.0. [dependabot[bot]]

  Bumps [paambaati/codeclimate-action](https://github.com/paambaati/codeclimate-action) from 8.0.0 to 9.0.0.
  - [Release notes](https://github.com/paambaati/codeclimate-action/releases)
  - [Changelog](https://github.com/paambaati/codeclimate-action/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/paambaati/codeclimate-action/compare/v8.0.0...v9.0.0)

  ---
  updated-dependencies:
  - dependency-name: paambaati/codeclimate-action
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...

* Build(deps): bump pypa/gh-action-pypi-publish from 1.4.2 to 1.9.0. [dependabot[bot]]

  Bumps [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish) from 1.4.2 to 1.9.0.
  - [Release notes](https://github.com/pypa/gh-action-pypi-publish/releases)
  - [Commits](https://github.com/pypa/gh-action-pypi-publish/compare/27b31702a0e7fc50959f5ad993c78deac1bdfc29...ec4db0b4ddc65acdf4bff5fa45ac92d78b56bdf0)

  ---
  updated-dependencies:
  - dependency-name: pypa/gh-action-pypi-publish
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...

* Build(deps): bump urllib3 from 2.2.1 to 2.2.2. [dependabot[bot]]

  Bumps [urllib3](https://github.com/urllib3/urllib3) from 2.2.1 to 2.2.2.
  - [Release notes](https://github.com/urllib3/urllib3/releases)
  - [Changelog](https://github.com/urllib3/urllib3/blob/main/CHANGES.rst)
  - [Commits](https://github.com/urllib3/urllib3/compare/2.2.1...2.2.2)

  ---
  updated-dependencies:
  - dependency-name: urllib3
    dependency-type: direct:production
  ...


## 3.0.5 (2024-04-16)

### Fix

* Correct bad release. [Ben Dalling]

* Correct version extraction after Python package updates. [Ben Dalling]


## 3.0.4 (2024-03-10)

### Fix

* Fix release. [Ben Dalling]


## 3.0.3 (2024-03-10)

### Fix

* Update licence. [Ben Dalling]

### Other

* Build(deps): bump gitpython from 3.1.37 to 3.1.41. [dependabot[bot]]

  Bumps [gitpython](https://github.com/gitpython-developers/GitPython) from 3.1.37 to 3.1.41.
  - [Release notes](https://github.com/gitpython-developers/GitPython/releases)
  - [Changelog](https://github.com/gitpython-developers/GitPython/blob/main/CHANGES)
  - [Commits](https://github.com/gitpython-developers/GitPython/compare/3.1.37...3.1.41)

  ---
  updated-dependencies:
  - dependency-name: gitpython
    dependency-type: direct:production
  ...


## 3.0.2 (2023-11-16)

### Fix

* Correct expected version for release. [Ben Dalling]


## 3.0.1 (2023-11-16)

### New

* Test against pytest-testinfra 10. [Ben Dalling]

* Test against pytest-bdd 8. [Ben Dalling]

### Fix

* Resolve CWE-563. [Ben Dalling]

### Other

* Build(deps): bump urllib3 from 2.0.5 to 2.0.7. [dependabot[bot]]

  Bumps [urllib3](https://github.com/urllib3/urllib3) from 2.0.5 to 2.0.7.
  - [Release notes](https://github.com/urllib3/urllib3/releases)
  - [Changelog](https://github.com/urllib3/urllib3/blob/main/CHANGES.rst)
  - [Commits](https://github.com/urllib3/urllib3/compare/v2.0.5...2.0.7)

  ---
  updated-dependencies:
  - dependency-name: urllib3
    dependency-type: direct:production
  ...

* Build(deps): bump gitpython from 3.1.34 to 3.1.35. [dependabot[bot]]

  Bumps [gitpython](https://github.com/gitpython-developers/GitPython) from 3.1.34 to 3.1.35.
  - [Release notes](https://github.com/gitpython-developers/GitPython/releases)
  - [Changelog](https://github.com/gitpython-developers/GitPython/blob/main/CHANGES)
  - [Commits](https://github.com/gitpython-developers/GitPython/compare/3.1.34...3.1.35)

  ---
  updated-dependencies:
  - dependency-name: gitpython
    dependency-type: direct:production
  ...

* Build(deps): bump urllib3 from 2.0.4 to 2.0.6. [dependabot[bot]]

  Bumps [urllib3](https://github.com/urllib3/urllib3) from 2.0.4 to 2.0.6.
  - [Release notes](https://github.com/urllib3/urllib3/releases)
  - [Changelog](https://github.com/urllib3/urllib3/blob/main/CHANGES.rst)
  - [Commits](https://github.com/urllib3/urllib3/compare/2.0.4...2.0.6)

  ---
  updated-dependencies:
  - dependency-name: urllib3
    dependency-type: direct:production
  ...


## 3.0.0 (2023-09-06)

### New

* Add File Executable Checks. [Ben Dalling]

* Add group membership tests to user and group. [Ben Dalling]

### Changes

* Breaking changes to the DSL. [Ben Dalling]

* TestInfra 9. [Ben Dalling]

* Drop support for EOL Python versions (3.6, 3.7 and 3.8). [Ben Dalling]

### Other

* Build(deps): bump gitpython from 3.1.31 to 3.1.32. [dependabot[bot]]

  Bumps [gitpython](https://github.com/gitpython-developers/GitPython) from 3.1.31 to 3.1.32.
  - [Release notes](https://github.com/gitpython-developers/GitPython/releases)
  - [Changelog](https://github.com/gitpython-developers/GitPython/blob/main/CHANGES)
  - [Commits](https://github.com/gitpython-developers/GitPython/compare/3.1.31...3.1.32)

  ---
  updated-dependencies:
  - dependency-name: gitpython
    dependency-type: direct:production
  ...


## 2.2.6 (2023-06-12)

### Fix

* Pytest-testinfra 8.* is available. [Ben Dalling]


## 2.2.5 (2023-02-26)

### Fix

* Migrate from League of Crafty Programmers to Cloud Based DQ. [Ben Dalling]

* Tests/resources/requirements-latest.txt to reduce vulnerabilities. [snyk-bot]

  The following vulnerabilities are fixed by pinning transitive dependencies:
  - https://snyk.io/vuln/SNYK-PYTHON-SETUPTOOLS-3180412


## 2.2.4 (2022-12-31)

### New

* Successfully tested compliance against pytest-testinfra 7. [Ben Dalling]

### Fix

* Requirements.txt to reduce vulnerabilities. [snyk-bot]

  The following vulnerabilities are fixed by pinning transitive dependencies:
  - https://snyk.io/vuln/SNYK-PYTHON-GITPYTHON-3113858

* Correct issues identified by CodeQL. [Ben Dalling]

* Requirements.txt to reduce vulnerabilities. [snyk-bot]

  The following vulnerabilities are fixed by pinning transitive dependencies:
  - https://snyk.io/vuln/SNYK-PYTHON-SETUPTOOLS-3113904

### Other

* Add CodeQL workflow for GitHub code scanning. [LGTM Migrator]


## 2.2.3 (2022-11-11)

### Fix

* Refactor "When" steps after update to pytest-bdd. [Ben Dalling]


## 2.2.2 (2022-11-09)

### Fix

* Temporary work around until problem with pytest-bdd>=6.1.0 is fixed. [Ben Dalling]


## 2.2.1 (2022-10-18)

### Fix

* Ensure JMESPath is installed as a requirement. [Ben Dalling]


## 2.2.0 (2022-10-15)

### New

* Allow JMESPath interrogation of files. [Ben Dalling]


## 2.1.0 (2022-10-01)

### New

* Add documentation for the expected_value fixture. [Ben Dalling]

* Add a check to ensure text is absent from a command stream. [Ben Dalling]

* Add the expected_value fixture. [Ben Dalling]

### Fix

* Suppress already-imported warning: PYTEST_DONT_REWRITE. [Ben Dalling]

* The python-flake8 (1.1.1) package is not compatible with flake8 >= 5.0.0. [Ben Dalling]


## 2.0.0 (2022-07-21)

### New

* Add "When" step to allow skipping of tests depending on environment variable. [Ben Dalling]

### Changes

* Add details on upgrading from 1.X.X to 2.0.0. [Ben Dalling]

* Add the Snyk badge and reduce the size of the step functions. [Ben Dalling]

### Fix

* Refactor Markdown. [Ben Dalling]


## 1.0.6 (2022-07-18)

### Fix

* Correct code to work with pytest-bdd 6.0.1. [Ben Dalling]


## 1.0.5 (2022-07-17)

### Fix

* Fix the dynamic install requirements in setup.py. [Ben Dalling]


## 1.0.4 (2022-07-17)

### Fix

* Missing a comma in the version specifications for requirements. [Ben Dalling]


## 1.0.3 (2022-07-17)

### Fix

* Correct SemVer version for pytest-bdd requirement. [Ben Dalling]


## 1.0.2 (2022-07-17)

### Fix

* Correct the allowed range for pytest-bdd and pytest-testinfra (setup.py). [Ben Dalling]


## 1.0.1 (2022-07-17)

### Fix

* Temp disable of latest checks to cut a release. [Ben Dalling]

* Correct the allowed range for pytest-bdd and pytest-testinfra. [Ben Dalling]

* Reduce the size of testinfra_bdd/__init__.py. [Ben Dalling]


## 1.0.0 (2022-06-02)

### New

* Add address, port and socket checks. [Ben Dalling]

* Add process checks. [Ben Dalling]

* Add Pip package checks. [Ben Dalling]

### Fix

* Skip address and port tests on GitHub Actions as Azure blocks ICMP/Ping. [Ben Dalling]


## 0.3.0 (2022-06-01)

### New

* Allow the testing for a group properties. [Ben Dalling]


## 0.2.3 (2022-05-30)

### Fix

* Handle non-existent resources gracefully. [Ben Dalling]


## 0.2.2 (2022-05-23)

### Fix

* Ensure regex search in commount stream works. [Ben Dalling]


## 0.2.1 (2022-05-15)

### Fix

* Ensure install_requires has the required details in setup.py. [Ben Dalling]


## 0.2.0 (2022-05-14)

### New

* Add user checks to the fixtures. [Ben Dalling]

### Changes

* Correct minor typo. [Ben Dalling]


## 0.1.0 (2022-05-08)

### New

* Add checks for files. [Ben Dalling]

* Add checks for packages. [Ben Dalling]

* Add service checks. [Ben Dalling]

* Add documentation for the command and system info steps. [Ben Dalling]

* Implement fixtures from the host module. [Ben Dalling]

* Implement "When" Steps. [Ben Dalling]

* Add guidance on contributing. [Ben Dalling]

* Add code of conduct guidelines. [Ben Dalling]

* Implement "Given" Steps (fixes #1). [Ben Dalling]

### Fix

* Sort out YAML lint issues. [Ben Dalling]


## 0.0.2 (2022-05-02)

### Fix

* Correct release version. [Ben Dalling]


## 0.0.1 (2022-05-02)

### Changes

* Add CI status badge to the README.md file. [Ben Dalling]

### Fix

* Add missing requirements.txt file. [Ben Dalling]


## 0.0.0 (2022-05-02)

### New

* Add contents for a placeholder release. [Ben Dalling]

### Other

* Initial commit. [Ben Dalling]


