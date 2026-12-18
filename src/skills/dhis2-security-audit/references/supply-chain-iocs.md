# Supply-chain indicators of compromise

Known indicators from supply-chain attacks relevant to DHIS2 apps. SEC-SUPPLY-CHAIN checks the
repository against them in three ways:

- **Compromised npm packages:** OSV, which includes the OpenSSF malicious-packages feed and
  GitHub malware advisories (checklist item 10).
- **PolinRider** (malware committed into repositories, not published as a package): the DHIS2
  PolinRider scanner below.
- **New incidents:** if the DHIS2 security team has published a scanner or indicators for
  another incident, ask the user for them and use them the same way.

Attacks with no known indicators yet are left to the general checks in SEC-SUPPLY-CHAIN
(obfuscated code, disguised files, config files that run code, unexpected endpoints).

**Rules for the agent:**

- Report matches as Critical under SEC-SUPPLY-CHAIN, with their source.
- Don't invent indicators or keep your own list. Use only OSV, the DHIS2 scanner, and
  indicators the DHIS2 security team has published.
- If a check could not run (scanner not run, no network for OSV), say so under "Not checked".

## PolinRider scanner

PolinRider is a supply-chain campaign that has targeted DHIS2 repositories: obfuscated
loaders in config files (`d2.config.js`, `jest.config.js`, `tailwind.config.js`), "font"
files that are code, `.vscode` tasks that run on folder open, and payloads hidden on
non-default branches. DHIS2 publishes a read-only scanner that keeps the current indicators
(loader strings, file hashes, blockchain endpoints, wallet addresses) and checks every branch.

Downloads (same folder has `SHA256SUMS` and the GPG signature `SHA256SUMS.asc`):

- Linux: `https://releases.dhis2.org/security/utilities/polinrider_hunt_linux.sh`
- macOS: `https://releases.dhis2.org/security/utilities/polinrider_hunt_macos.sh`
- Windows: `https://releases.dhis2.org/security/utilities/polinrider_hunt_windows.ps1`

**How to run it in an audit:**

1. Ask the user before downloading and running it, or ask them to run it and paste the
   output. It is the only script the audit runs, and it doesn't run anything from the
   repository.
2. Download into an empty folder outside the repository, with `SHA256SUMS` and
   `SHA256SUMS.asc`. Verify: `sha256sum -c SHA256SUMS --ignore-missing` (macOS:
   `shasum -a 256 -c SHA256SUMS`), and `gpg --verify SHA256SUMS.asc SHA256SUMS` if the
   signing key is available. Don't run it if the hash doesn't match.
3. Run it in single-folder mode on the repository only. This scans files and every git
   branch, and skips the host checks:

    ```sh
    bash polinrider_hunt_linux.sh -folder /path/to/repo      # or _macos.sh
    powershell -ExecutionPolicy Bypass -File polinrider_hunt_windows.ps1 -Folder C:\path\to\repo
    ```

4. Read the result. Exit code 0 is clean, 1 is findings, 2 is an error (report as "Not
   checked"). Only `[ HIT ]` lines are findings; `[ OK ]`, `[INFO ]`, `[WARN ]` and section
   headers are normal. Each `[ HIT ]` names a file or repository: report it as Critical.

**If there is any `[ HIT ]`,** stop the audit and follow SEC-SUPPLY-CHAIN in
`remediation.md`. If the repository was ever opened in an editor, installed, built or run on
this machine, the machine is likely compromised:

- Tell the user to stop using the machine (no coding, no pushing, no logging in) and
  disconnect it from the internet.
- Tell them to contact the DHIS2 security team from a different, clean device before doing
  anything else.
- Deleting the file is not enough. Cleaning means wiping or reimaging the machine and rotating
  every credential used on it: GitHub tokens, SSH keys, OAuth apps and sessions; npm; cloud
  keys; DHIS2 logins; email; the password manager; and crypto wallets.

The scanner also has host checks (`--host`, for processes, startup items and browser data).
They are about the user's own machine, not the app, so they are not part of the audit.
Mention that the security team may ask for them after a hit.
