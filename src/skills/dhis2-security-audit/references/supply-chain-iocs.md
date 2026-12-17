# Supply-chain indicators of compromise

Known indicators from supply-chain attacks relevant to DHIS2 apps. SEC-SUPPLY-CHAIN searches
the repository (and, for App Platform apps, the lockfile) for every entry below.

**Rules for the agent:**

- Report matches as Critical under SEC-SUPPLY-CHAIN, with the entry's source.
- Never add, remove, or change entries yourself, and don't invent indicators. The team that
  runs App Hub reviews maintains this list.
- If the list is empty or older than three months, say so under "Not checked" ("IOC list
  empty" or "IOC list last updated <date>").

**Last updated:** not yet filled in

## How to add an entry

Add a row to the matching table with the value, the attack or advisory it comes from, and the
date. Prefer exact values (package name and version, file hash) over broad strings.

## Packages

Package names and versions known to be compromised. Search `package.json` and lockfiles.

| Package | Versions | Source | Added |
| ------- | -------- | ------ | ----- |

## Files

File names or paths dropped by known attacks, and SHA-256 hashes of known malicious files.
Search with `git ls-files` and `sha256sum`.

| File name or hash | Source | Added |
| ----------------- | ------ | ----- |

## Network

Domains, IP addresses, or URLs used by known attacks (exfiltration, payload download). Search
the whole repository, including config and build files.

| Domain, IP, or URL | Source | Added |
| ------------------ | ------ | ----- |

## Strings

Distinctive strings from known payloads (variable names, comments, encoded fragments).

| String | Source | Added |
| ------ | ------ | ----- |
