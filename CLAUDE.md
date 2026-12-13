# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`psr-discovery/all` is a Composer metapackage: installing it pulls in the eight `psr-discovery/*-implementations` packages of the [PSR Discovery](https://github.com/psr-discovery) suite, each of which pulls in `psr-discovery/discovery`. The repo is `composer.json` and `README.md`; there is no `src/`, no tests, and no Composer scripts.

## Commands

```bash
composer validate --strict
composer-normalize --dry-run
```

Those are the only checks that apply. CI (`.github/workflows/ci.yml`) runs both on pull requests and pushes to `1.x`, followed by a `Required` job that fails unless they passed and is the status check branch protection requires; the second is the standalone `ergebnis/composer-normalize` tool, which CI installs through `setup-php` and this package does not require, so install it yourself to run it locally. One more job, `Integration`, calls the workflow of `psr-discovery/integration-tests` with the commit under test: it installs this metapackage from that commit into applications built on Laravel, Symfony, the Auth0 SDK and others, on PHP 8.2 to 8.6, and checks what is discovered there. Unlike in the other repos it also runs on pushes to `1.x`, because this repo takes no pull requests, and `Required` does not wait for it. Dependabot checks the Composer requirements weekly. `mise.toml` pins PHP 8.2 like the other repos; run `mise trust` once.

## What changes here, and when

- The eight requirements are pinned at `^1`, so releases of the registry packages within 1.x need no change in this repo.
- When a new registry package joins the suite, add it to `require` and to both lists in `README.md`.
- A bump of the minimum PHP version is made in every repo of the suite together, this one included.
- Tags are unprefixed (`1.2.0`) on `1.x`.

## Things to know

- This repo does not take contributions. `.github/workflows/rep_readonly.yml` runs `dessant/repo-lockdown` on every new pull request, with a comment pointing people to the individual library repos. Issues are disabled on the repo, so the workflow's `issues` trigger never fires. Do not open pull requests here; changes are pushed to `1.x` by a maintainer. For the same reason there is no Dependabot configuration: its pull requests would be closed like any other. Bump the actions in the two workflows by hand when Dependabot bumps them in the other repos.
- `autoload` and `autoload-dev` point at `src` and `tests`, which do not exist, and `extra.merge-plugin` configures a plugin this package does not require. Both are leftovers from the library template and have no effect.
