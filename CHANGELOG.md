# Changelog

## [0.4.0](https://github.com/Victor02091/template_python_fastapi/compare/v0.3.3...v0.4.0) (2026-12-05)


### Features

* auto inject app version and description in fastapi to avoid duplicated information ([b5daffc](https://github.com/Victor02091/template_python_fastapi/commit/b5daffc30b7c7489aad75c65751c9f9853dace99))


### Bug Fixes

* remove default db values to catch missing config bugs early ([3df34f2](https://github.com/Victor02091/template_python_fastapi/commit/3df34f2a20c66a012e53d7d95064228bf8466fd7))
* remove useless python setup in CI ([40d4e52](https://github.com/Victor02091/template_python_fastapi/commit/40d4e525b149eb7b670e28e30eb26f8c69a07c78))

## [0.3.3](https://github.com/Victor02091/template_python_fastapi/compare/v0.3.2...v0.3.3) (2026-11-29)


### Bug Fixes

* verify release-please workflow ([f7851b4](https://github.com/Victor02091/template_python_fastapi/commit/f7851b44e11f0f42c83f3e4c5b57fef2b84763d5))

## 0.3.2 (2026-11-01)


### Bug Fixes

* remove space that makes copy command fail
* use new sqlalchemy workflow to make mypy happy
* resolve localhost to avoid IP issues in CI
* add missing asyncio deps
* use the latest commit to test template in ci
* allow all error retries in CI

### Documentation

* add copier terminal demo

### Miscellaneous Chores

* bump actions versions

## 0.3.1 (2026-09-05)


### Code Refactoring

* remove duplicate get_db dependency

## 0.3.0 (2026-08-07)


### Features

* use validators to check values
* auto format and fix code after generation
* add end generation message
* make output cleaner and use cross platform synthax

### Bug Fixes

* use uv to run python .setup.py

## 0.2.0 (2026-08-06)


### Features

* add timestamp mixin

### Bug Fixes

* correct copier-answers file generation

### Code Refactoring

* remove useless response model

### Miscellaneous Chores

* remove useless ipykernel from dev dependencies

## 0.1.2 (2026-08-04)


### Features

* add docs/oauth2-redirect in redirect uris

### Documentation

* improve readme

## 0.1.1 (2026-08-03)


### Features

* add swagger_ui config

### Bug Fixes

* move license outside template
* make main.py templatable

### Documentation

* add swagger ui doc

### Miscellaneous Chores

* add license

## 0.1.0 (2026-08-03)


### Features

* add oidc and keycloak config
* parametrize the template to use oidc and keycloak
* add keycloack doc in readme
* add contacts section in readme
* add more details on pydantic settings

### Bug Fixes

* install copier extensions in CI
* remove precommit hook from initial commit
* RBAC for keycloak and linting
* make api depend on keycloack
* remove old health.py from folder structure

### Documentation

* remove tests from doc
* add frontend template link
* add documentation for each template param
* add authentication and keycloack in features

### Miscellaneous Chores

* add CI to check template build
* add gitignore
* check linting and types in CI
* make ci matrix clearer and more robust

## 0.0.2 (2026-07-30)


### Documentation

* add readme

### Styles

* correct formatting

## 0.0.1 (2026-07-29)


### Features

* initial commit
* first template version
* add volumes to enable hot reload
* upgrade readme
* more exhaustive gitignore
* add vscode config
* upgrade dockerfile
