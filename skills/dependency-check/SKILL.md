---
name: dependency-check
description: Use when about to add, recommend or replace a third-party package, when about to hand-write a parser, a codec or other code for a standard format, protocol or well-known problem, and when reviewing code or a proposal that does either.
---

# dependency-check

## Overview

A dependency is checked before it is recommended, not after someone agreed to it. Own code for a standard format is written only after a search for a library.

The checks are cheap. The order is the rule: search, check, then recommend. A project `AGENTS.md` or `CLAUDE.md` overrides this skill: it may add checks, drop some or name the licenses it allows. Read it first.

## Library before own code

- Before writing own code for a standard format, a protocol or a well-known problem, search for an existing library: archive formats, date handling, parsers, signing. Look at what the project already installs, then at the registry.
- State the comparison: the candidates, which one and why, or why own code after all.
- Own code is a valid outcome of the search, such as when every candidate fails a check. It is never a way around the search.
- The same holds in review. Own code for a standard format without a comparison is a finding, whoever wrote it.

## Checks before recommending

Run them in this order, cheapest first, for the version that will be used. A stop ends the check of that candidate and goes into the report.

| Check           | How                                                                                                                                            | Stop                                                                                         |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| License         | The declared license of the package and of every transitive dependency it brings. For a hosted or freemium offering, the limits of its plan.   | No license, a license the project does not allow, or a limit the planned use exceeds.        |
| Vulnerabilities | Known advisories from OSV or the GitHub advisory database, each with its affected range.                                                       | The version to be used lies in an affected range.                                            |
| Maintenance     | Repository archived or not, package deprecated or not, date of the last release, release cadence, number of maintainers, count of open issues. | Archived or deprecated. The rest are signals to report, not stops.                           |
| Install scripts | `preinstall`, `install` and `postinstall` in the package and in every transitive dependency.                                                   | A script nobody has read. Read it, report what it does, and let the user decide.             |
| Footprint       | Number of transitive dependencies. Types shipped with the package or in a separate one.                                                        | None. Report the numbers.                                                                    |
| Fit             | The needed capability, found in the README or the source of that version.                                                                      | Not found there. Memory is not a source, neither for "it can" nor for "the other one can't". |

Only package names and versions go to a registry or an advisory service. Nothing about the project does.

### With npm

Run these in an empty directory outside the project. Nothing reaches the project's manifest or lockfile before the checks pass, and `--ignore-scripts` keeps install scripts from running.

```sh
npm view <pkg>@<version> version license dependencies maintainers repository.url types --json
npm view <pkg> time --json
npm view <pkg>@<version> deprecated

curl -s -d '{"package":{"name":"<pkg>","ecosystem":"npm"}}' https://api.osv.dev/v1/query | jq -c '.vulns[]? | {id, ranges: [.affected[].ranges[].events]}'
gh api 'advisories?ecosystem=npm&affects=<pkg>@<version>' -q '.[].ghsa_id'
gh api repos/<owner>/<repo> -q '{archived,pushed_at,open_issues_count}'

npm init -y && npm install --ignore-scripts --save-exact <pkg>@<version>
npm ls --all
npm query '*' | jq -c '.[] | {name, version, license}'
npm query ':attr(scripts, [preinstall]), :attr(scripts, [install]), :attr(scripts, [postinstall])' | jq -c '.[] | {name, version, scripts}'
npm audit
```

- `npm view … deprecated` prints nothing for a package that is not deprecated.
- The OSV query without a version lists every advisory of the package with its ranges. With `"version":"<version>"` added to the body it returns `{}` when that version is not affected.
- `npm query` and `npm audit` read the installed tree, so they cover the transitive dependencies. The first line of `npm query '*'` is the scratch project itself.
- An empty result of the script query means no package in the tree has an install script.
- Read the fit from `node_modules/<pkg>/README.md` and the source next to it. That is the version that was installed, not the one on the default branch.

## Replacing own code

- Run the existing tests of the own code against the library before removing anything.
- Run both on real data, the files or payloads the project actually handles, and compare the results.
- Name every behaviour that gets stricter or looser, such as an input the old code accepted and the library rejects.
- Remove the old code after that, not before.

## Version

- Pin the version the way the project pins its other dependencies, and name it in the recommendation.
- The checks hold for that version only.

## Reporting

The recommendation carries the checks and their results, so the reader does not have to ask. It comes before the dependency is added and before anyone is asked to approve it.

```markdown
**Recommendation:** `<pkg>` `<version>` for <need>, instead of <own code or other candidate>.

**Compared:** `<candidate>` dropped because <reason>, seen in <file or command>.

| Check           | Result                                                                             |
| --------------- | ---------------------------------------------------------------------------------- |
| License         | <license>. <n> transitive dependencies: <licenses>.                                |
| Vulnerabilities | <advisory id>, affects <range>. <version> is not affected. Source: OSV, npm audit. |
| Maintenance     | Not archived, not deprecated. Last release <date>, <n> releases in the last year.  |
| Install scripts | None in <n> packages.                                                              |
| Footprint       | <n> transitive dependencies. Types in `<package>`.                                 |
| Fit             | <capability>, README of <version>, section <name>.                                 |

**Changes in behaviour:** <stricter or looser than the code it replaces, or none found in <n> tests and <n> real files>.

**Not checked:** <such as: source not audited, license texts not read beyond the declared field>.
```

- Every result names where it comes from. A result without a source is a guess.
- "Not checked" is never left out. If everything was checked, it says so.

## Red flags

| Thought                                             | Reality                                                                    |
| --------------------------------------------------- | -------------------------------------------------------------------------- |
| "It's a well-known package, no need to check"       | Popularity is none of the checks. Run them.                                |
| "I remember that library can't do X"                | Memory is not a source. Read the README or source of that version.         |
| "I'll check the license after they agree"           | The agreement rests on the checks. Check first, then recommend.            |
| "The format is simple, I'll parse it myself"        | Search first and state the comparison. Own code is a result of the search. |
| "The registry says MIT"                             | That is one package. Every transitive dependency declares its own license. |
| "There is an advisory, so the package is out"       | Compare the affected range with the version to be used.                    |
| "I only review, the other agent chose to write it"  | Own code for a standard format without a comparison is a finding.          |
| "The library works, the old parser can go"          | Run the old tests against it and compare on real data first.               |
| "I'll install it in the project to have a look"     | Look in a scratch directory with install scripts off.                      |
| "Nobody asked about maintenance or install scripts" | The report lists every check and what was not checked, unasked.            |
