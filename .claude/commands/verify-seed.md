# Verify Seed Integrity

Offline check of repository files against `SHA256SUMS`. Read-only; never edits the manifest.

## Input

$ARGUMENTS — optional path to an alternate manifest. Defaults to `./SHA256SUMS`.

## Process

1. Confirm the manifest exists; if not, stop and report `BLOCKED: manifest missing`.
2. Run `sha256sum -c --strict <manifest>` from the repository root.
3. List files present in the repository but absent from the manifest (ignore `.git/` and
   the manifest itself).
4. Parse each `fixtures/*.json` with `python3 -I -m json.tool` to confirm it is valid JSON.
5. Do not regenerate the manifest, fix mismatches or execute any repository content.

## Output

| File | Result |
|------|--------|

Then a one-line verdict: `PASS`, `FAIL (n mismatched / n missing / n unlisted)` or `BLOCKED`.
State that the manifest is unsigned, so a match proves consistency, not provenance.
