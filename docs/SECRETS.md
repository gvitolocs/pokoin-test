# Secrets (scan gate and allowlist)

The only credentials this repository uses are the Cloudflare ones of the media upload:
`CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`, which `scripts/upload-media-r2.sh`
reads from `~/.config/pokoin/cloudflare.env` — a file outside the repository — or from the
environment that runs it. Nothing secret is committed: not to a feature branch, not
"temporarily", not in a test. `.env` and every `.env.<name>` path are gitignored, templates
included, so a broad `git add` cannot stage one.

## Running the scan

```bash
gitleaks dir . --redact --no-banner; echo exit=$?   # 0 == clean
```

`--redact` keeps the matched value out of your terminal and out of CI logs, and is never
dropped from a command anyone pastes afterwards. The scan is only a gate while it stays
clean: a new real secret must be finding number one, not number 1970. Do not "fix" a red
scan by widening the allowlist. This repository has no git hook that scans; `secret-gate`
in CI is the gate, and `scripts/ci-secret-scan.test.sh` is its test.

## What the allowlist covers

[../.gitleaks.toml](../.gitleaks.toml) extends the default rules (`[extend] useDefault = true`)
and allowlists exactly one path. No rule is disabled.

| Allowlisted | Why it is not a secret |
| --- | --- |
| `media-manifest\.json$`, the generated manifest | the object keys of the public `pokoin-test-media` bucket — the data file `scripts/media-manifest.mjs` generates at the repository root and the site reads, whose key names the generic rule reads as high-entropy strings |

## Adding an entry

One entry per reason, with a `description` that states why the string is public or
test-only.

- Anchor on the **identifier**, never on the value. A regex of the value, or of a value
  prefix, is a secret scanner that no longer detects that secret.
- Prefer `regexTarget = "line"` over `paths`. gitleaks evaluates `paths` and `regexes` of
  one entry with **OR**, so an entry that lists a path allowlists every rule over that whole
  file — a real secret committed there is then invisible. Keep `paths` for data files that
  cannot hold a credential, and anchor them at the start too: `^media-manifest\.json$` holds
  the entry to the root file, while a pattern without the `^` covers `src/media-manifest.json`
  as well.
- Never allowlist a directory of source, the whole `src/` tree, or a rule.
- Anchor a `paths` pattern on the **end**, not the start. gitleaks matches `paths` against the path of
  the finding, which is relative to the scan root for a directory scan but absolute for the
  `git archive` export the tree step scans, so `^media-manifest\.json$` suppresses nothing there. The
  cost is that a file of that name deeper in the tree is exempt too, which is why `paths` stays
  reserved for data files that cannot hold a credential.
- Re-run the full scan afterwards and check that removing the new entry brings back exactly
  the findings it is meant to cover, and that the entry reports nothing it should not. Run it through
  `scripts/ci-secret-scan.sh` too, not only `gitleaks dir .`: the two scans hand `paths` different
  looking strings.

A change to the allowlist makes `secret-gate` fail by design: the guard step fails on any
change to `.gitleaks.toml` in the scanned range, on a `.gitleaksignore` file, and on an added
inline allow comment. No trailer, label or variable turns it green. An agent never changes the
allowlist: the owner does, as a commit of its own, reviewed on its own.

## The scan in CI

`.github/workflows/secrets-ci.yml` runs one job, `secret-gate`, on every pull request, every
push to `main` and every manual run. It installs gitleaks 8.30.1 from the release archive and
checks its sha256 before use, then runs `scripts/ci-secret-scan.sh --base <base>` and
`scripts/ci-secret-scan.test.sh`. The checkout pins `actions/checkout` to a full commit sha and
carries no credentials (`persist-credentials: false`) and the whole history (`fetch-depth: 0`),
which is what the range step needs. The scan has three steps, all run:

1. **range scan**: gitleaks over every commit of `<base>..<head>`, so a secret that was added
   and removed again inside the range is still found;
2. **tree scan**: gitleaks over an export of the tracked files of HEAD (`git archive HEAD`
   unpacked into a temporary directory, scanned with this repository's `.gitleaks.toml`), so
   `node_modules/`, `dist/` and anything else untracked in a work tree are not scanned;
3. **allowlist guard**: fails on any change to `.gitleaks.toml` in the range, on a
   `.gitleaksignore` file, and on an added inline allow comment.

## When the scan finds something

A finding on new or changed content is treated as a live secret.

1. Do not commit, and do not allowlist it.
2. Remove it from the file — including from history if it was already committed
   (`git commit --amend` on an unpushed commit; a pushed commit means the value is public).
3. If the value ever reached a remote, rotate it and consider the old one burned; a redacted
   scan log does not un-publish it.
4. Tell the owner of the credential (and the person who wrote it) what was exposed, where, and
   that it has been rotated.
5. Keep the value in the credentials file or the environment, then confirm
   `gitleaks dir . --redact --no-banner` exits 0.
