# Verify Seed Integrity

Offline check of repository files against `SHA256SUMS`. Read-only; never edits the manifest.

## Input

None. The manifest is always `./SHA256SUMS` at the repository root; alternate manifests are not
accepted. Ignore any arguments.

## Process

1. Confirm `./SHA256SUMS` exists; if not, stop and report `BLOCKED: manifest missing`.
2. Validate every entry before reading any file: reject the whole manifest (`BLOCKED`) if an entry
   is malformed, is an absolute path, contains a `..` segment, names a symlink, or resolves
   (realpath) outside the repository root.
3. Only then run `sha256sum -c --strict SHA256SUMS` from the repository root.
4. List files present in the repository but absent from the manifest (ignore `.git/` and
   the manifest itself).
5. Parse each `fixtures/*.json` with `python3 -I -m json.tool` to confirm it is valid JSON.
6. Do not regenerate the manifest, fix mismatches or execute any repository content.

## Output

| File | Result |
|------|--------|

Then a one-line verdict: `PASS`, `FAIL (n mismatched / n missing / n unlisted)` or `BLOCKED`.
State the commit verified (`git rev-parse HEAD`) and that the manifest is unsigned, so a match
proves consistency, not authenticated provenance.
