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

| Check           | How                                                                                                                                                                                                                       | Stop                                                                                                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| License         | The declared license of the package and of every transitive dependency it brings. For a hosted or freemium offering, the limits of its plan.                                                                              | No license, neither declared nor as a file in the package, a license the project does not allow, or a limit the planned use exceeds.                                                                    |
| Vulnerabilities | Known advisories, malware included, from OSV or the GitHub advisory database, each with its affected range. For the package and for every transitive dependency, in the versions the project will get.                    | The version to be used lies in an affected range. For a transitive dependency: malware, even when a clean release is in range, or a high or critical advisory without a fix inside the declared ranges. |
| Maintenance     | Repository archived or not, package deprecated or not, date of the last release, release cadence, number of maintainers, count of open issues.                                                                            | Archived, deprecated, or the repository is gone. The rest are signals to report, not stops.                                                                                                             |
| Install scripts | `preinstall`, `install` and `postinstall` in the package and in every transitive dependency, and the native build npm starts for a `binding.gyp` without a script. On every platform, not only the one the check runs on. | A script nobody has read. Read it, report what it does, and let the user decide.                                                                                                                        |
| Footprint       | Number of transitive dependencies. Types shipped with the package or in a separate one.                                                                                                                                   | None. Report the numbers.                                                                                                                                                                               |
| Fit             | The needed capability, found in the README or the source of that version.                                                                                                                                                 | Not found there. Memory is not a source, neither for "it can" nor for "the other one can't".                                                                                                            |

Only package names and versions go to a registry or an advisory service. Nothing else about the project does. `npm audit` sends the names and versions of the whole lockfile, as it does in the project itself.

### With npm

Run the checks on a copy of the project's manifests and lockfile, outside the project. The copy resolves to the versions the project will really get; an empty directory resolves to the newest ones. Nothing reaches the project before the checks pass, and `--package-lock-only` with `--ignore-scripts` installs nothing and runs nothing.

About the package, from anywhere:

```sh
npm view <pkg>@<version> version license licenses dependencies maintainers repository.url types --json
npm view <pkg> time --json
npm view <pkg>@<version> deprecated
gh api repos/<owner>/<repo> -q '{archived,pushed_at,open_issues_count}'

osv() { curl -sS --fail-with-body -d "$1" https://api.osv.dev/v1/query | jq -c 'if .code or .message then error(.message) else [.vulns[]?] end'; }
osv '{"version":"<version>","package":{"name":"<pkg>","ecosystem":"npm"}}' | jq -c 'map(.id)'
osv '{"package":{"name":"<pkg>","ecosystem":"npm"}}' | jq -c 'map({id, affected: [.affected[] | select(.package.name=="<pkg>" and .package.ecosystem=="npm") | {ranges: [.ranges[]?.events], versions}]})'
for type in reviewed malware; do
  gh api "advisories?ecosystem=npm&affects=<pkg>@<version>&type=$type" -q '.[] | select(.withdrawn_at == null) | .ghsa_id'
done
```

Copy the manifests, from the project root:

```sh
scratch=$(mktemp -d)
git ls-files --cached --others --exclude-standard -- package.json '*/package.json' package-lock.json .npmrc | tar -cf - -T - | tar -xf - -C "${scratch:?}"
ls "$scratch/package.json" && cp "$scratch/package-lock.json" "$scratch/before.json" && echo "$scratch"
```

No path printed means the manifest or the lockfile did not arrive: stop. Otherwise start every later call with `cd <printed path> &&`. Neither `$scratch` nor the directory is sure to survive into the next call, and the same commands in the project root change the project.

About the tree, in the copy:

```sh
cd <printed path> &&
npm install --package-lock-only --ignore-scripts --save-exact <pkg>@<version> &&
npm query --package-lock-only '[name="<pkg>"][version="<version>"], [name="<pkg>"][version="<version>"] *' > query.json &&
jq --slurpfile before before.json '[$before[0].packages | to_entries[] | "\(.value.name // (.key | sub(".*node_modules/"; "")))@\(.value.version)"] as $old | map(.new = ("\(.name)@\(.version)" | IN($old[]) | not))' query.json > tree.json &&
jq -e 'any(.[]; .name=="<pkg>" and .version=="<version>")' tree.json &&
jq -c '.[] | {name, version, license, new, hasInstallScript}' tree.json &&
{ npm audit --package-lock-only --json > audit.json
  jq -c --slurpfile tree tree.json '.vulnerabilities[] | select(any(.nodes[]; IN($tree[0][].location))) | {name, severity, range, fixAvailable, advisories: [.via[] | objects | {url, title, cwe}]}' audit.json; }
```

```sh
cd <printed path> &&
tarball=$(npm pack <pkg>@<version> --silent) && mkdir candidate && tar -xzf "$tarball" -C candidate --strip-components=1
```

- In a monorepo, add `-w <workspace>` to `npm install`.
- Without a `package-lock.json`, such as with pnpm or yarn, the copy does not work: npm rejects `workspace:` specifiers and does not read `pnpm-workspace.yaml`. Use an empty project as the copy instead: `cd "$(mktemp -d)" && npm init -y && echo '{"packages":{}}' > before.json && pwd`. Its versions are the newest ones, not the project's, and every package counts as new. Say so under "Not checked". Once the package is approved, write only the project's lockfile and audit that before anything is installed, with pnpm: `pnpm add --lockfile-only --ignore-scripts <pkg>@<version>`, then `pnpm audit`.
- `npm view … deprecated` prints nothing for a package that is not deprecated.
- `gh api repos/…` follows a renamed or transferred repository, so 404 means it is deleted or not public. `npm view <pkg> repository.url`, without a version, may name a newer one. If that is missing or answers 404 too, the repository is gone.
- Both OSV queries print `[]` when there is nothing: the first when the version is not affected, the second when the package has no advisory at all. No output or an error means the query failed. That is not a clean result: repeat it. A malware advisory often names `versions` and has no range.
- The tree block stops at the first command that fails, and `true` from `jq -e` confirms that the tree holds the version to be used. Without it there is no result. `ETARGET` means the version is not on the registry, which is what happens to a compromised release that was pulled.
- `tree.json` holds the package and everything it needs, for all platforms, peer dependencies included. `new: true` marks what the project does not have yet. The footprint is the number of new ones without the package itself.
- `new: false` is already in the project, often as a peer such as `react`. Report its advisories separately, as the project's own. They are a stop only for malware, or when the package needs the affected version through its own `dependencies`.
- `license: null` is not yet "no license". Older packages declare `licenses`: look at `npm view <name>@<version> license licenses`, then for a license file in the package.
- `hasInstallScript` includes the implicit `binding.gyp` build. Read what runs with `npm view <name>@<version> scripts` and in the unpacked package.
- `npm audit` exits with 1 when it finds something. An error from the `jq` line after it, such as "Cannot iterate over null", means the audit itself failed. That is not a clean result: repeat it.
- `CWE-506` marks malware. It is a stop anywhere in the tree, whatever `fixAvailable` says. With `new: false` the project already has it: tell the user at once.
- `fixAvailable: true` means a fix inside the declared ranges. Run `npm audit fix --package-lock-only --ignore-scripts` in the copy, repeat the tree checks, and name the update in the recommendation. In the project the lockfile is fixed before anything is installed: `npm install --package-lock-only --ignore-scripts --save-exact <pkg>@<version>`, `npm update <name> --package-lock-only --ignore-scripts`, then `npm ci`. Any other value means the declared ranges allow no fix. An entry without `advisories` is affected only through one of its dependencies.
- Read the fit from the README and the source in `candidate/`. That is the version to be used, not the one on the default branch.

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

| Check           | Result                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------ |
| License         | <license>. <n> transitive dependencies: <licenses>.                                        |
| Vulnerabilities | <advisory id>, affects <range>. <version> is not affected. Source: OSV, GitHub advisories. |
| … transitive    | <n> dependencies: <none, or package, advisory id, severity and fix>. Source: npm audit.    |
| Maintenance     | Not archived, not deprecated. Last release <date>, <n> releases in the last year.          |
| Install scripts | None in <n> packages, all platforms.                                                       |
| Footprint       | <n> transitive dependencies. Types in `<package>`.                                         |
| Fit             | <capability>, README of <version>, section <name>.                                         |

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
| "I'll install it in the project to have a look"     | Look in a scratch copy with install scripts off.                           |
| "The package itself has no advisory"                | Its dependencies may. Report the audit of the whole tree.                  |
| "Nobody asked about maintenance or install scripts" | The report lists every check and what was not checked, unasked.            |
