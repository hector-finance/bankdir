---
name: registry-update
description: Guide the user through finishing the weekly registry update of bankdir. Reads the latest update-registries GitHub Actions run, finds or opens the registry-update pull request, then has the user download the manual sources (SWIFT IBAN registry, Lithuania, Norway) and any source that failed in CI from a browser, runs them locally and adds them to that same pull request. Use when the user asks to "do the registry update", "finish the registry PR", "update the manual registries", "update iban/lt/no", or mentions a failing update-registries run.
---

# Registry update

The `update-registries` workflow (`.github/workflows/update-registries.yml`) runs every Monday,
updates the automatic sources and force-pushes one commit to the `registry-update` branch. The
manual sources, and the sources that failed in CI, have to be done by hand from files the user
downloads in a browser. This skill gathers all of that into the one `registry-update` pull
request.

Repository: `hector-finance/bankdir`. Pass `-R hector-finance/bankdir` to every `gh` command.

## Rules

- Never get around a site that blocks automated downloads (browser User-Agent, headless browser,
  cookies copied from a browser, proxies). The user downloads the file in their browser.
- Never commit a downloaded file. Only `data/` and `bicdir/data/` change on `registry-update`.
- Never force-push `registry-update`, and never push code changes to it: the next weekly run
  rebuilds that branch from `main` and discards anything on it. A code fix (a source whose
  layout changed, a source to make manual) goes in its own branch and pull request.
- Don't merge the pull request; the user does.

## 1. Read the latest run

```sh
gh run list -R hector-finance/bankdir -w update-registries -L 1 \
  --json databaseId,status,conclusion,createdAt,url
gh run view <id> -R hector-finance/bankdir --log > "$SCRATCH/update.log"
grep -E -- '---> ([a-z]+ failed|[a-z]+: the changes have problems|Failed:)' "$SCRATCH/update.log"
```

(`$SCRATCH` is the session scratchpad.) The run is green even when sources failed: the update
step has `continue-on-error`. Read the log, not the conclusion. Note for each source in trouble:

- **failed**: the line `---> <src> failed: <error>` (HTTP 403, timeout, parse error).
- **reverted**: `---> <src>: the changes have problems and were reverted`; the `PROBLEM:` lines
  above it say why (too many retired codes, invalid BICs...).

Also check whether `go test` failed (`❌ \`go test\` fails` in the run summary or the Test step).

If the run is older than the last Monday 05:23 UTC, or still running, say so before going on.

## 2. Find the pull request

```sh
gh pr list -R hector-finance/bankdir --head registry-update --state open --json number,url,title
git ls-remote --heads origin registry-update
```

- **Open PR**: use it.
- **Branch but no PR**: give the user the compare link from the run
  (`https://github.com/hector-finance/bankdir/compare/main...registry-update?expand=1`). Opening
  it there fills in the title and description from the branch's commit. Wait for the PR number.
- **No branch**: the automatic sources were in sync. If manual sources still need an update,
  create `registry-update` from `origin/main` and open the PR yourself after step 5 (ask first),
  with the summaries of step 4 as its description.

Work in a separate worktree so the user's checkout isn't touched:

```sh
git fetch origin
git worktree add -B registry-update "$SCRATCH/wt" origin/registry-update
```

## 3. Have the user download the files

List the sources with `go run ./cmd/bankdir-update -list`. Ask the user to download, in a
browser, every manual source plus every failed or reverted source that has a manual mode:

| Source | Page | File to download |
|---|---|---|
| `iban` | https://www.swift.com/standards/data-standards/iban-international-bank-account-number | "IBAN Registry (TXT)" |
| `lt` | https://www.lb.lt/zinynai/branches.aspx | the branches XML file |
| `no` | https://www.bits.no/document/iban/ | the XLSX file (the URL downloads it directly) |

Ask for the path of each file. They usually land in `~/Downloads`. If reading it fails with
"Operation not permitted", macOS is blocking the IDE or terminal from Downloads: ask the user to
drag the files into the repository folder, or to run
`! tccutil reset SystemPolicyDownloadsFolder <bundle id of the app>` (the app's bundle id is in
`$__CFBundleIdentifier`) and allow the dialog on the next read. Copy each file into its own
directory under `$SCRATCH` before using it.

For a failed **automatic** source (no manual mode):

1. Retry it locally: `go run ./cmd/bankdir-update -root "$SCRATCH/wt" <src>`. Some sites only
   block cloud IP ranges, and others fail now and then.
2. If it still fails with a block (403 for every client, a bot challenge): tell the user it
   should become a manual source like `no` (see the `Manual: true` sources in
   `internal/updater/src_simple.go`). That is a code change for a separate PR; don't do it on
   `registry-update`.
3. If it fails to parse, or was reverted with problems: the source likely changed its layout.
   Show the error and the `PROBLEM:` lines. Use `-force` only if the user has reviewed the
   changes and agrees they are real (e.g. a bank merger that retires many codes at once).

## 4. Run the sources

Build once from the checked-out code, then run each source against the worktree:

```sh
go build -o "$SCRATCH/bin/bankdir-update" ./cmd/bankdir-update
"$SCRATCH/bin/bankdir-update" -root "$SCRATCH/wt" -markdown "$SCRATCH/<src>.md" -input <file> <src>
```

Exit status 1 means the source failed or was reverted: show the output and stop for that
source. "Kept delisted" lines are codes already marked delisted, not new changes. If
`git -C "$SCRATCH/wt" status --short` shows no change, the source was already up to date: say so
and skip it.

Then run the tests on the result: `(cd "$SCRATCH/wt" && go test ./...)`.

## 5. Add to the pull request

Show the user the changes per source (the `$SCRATCH/<src>.md` summaries and
`git -C "$SCRATCH/wt" diff --stat`), then commit each source on its own and push:

```sh
git -C "$SCRATCH/wt" add -A -- data bicdir/data
git -C "$SCRATCH/wt" commit -m "Update <src> from the file downloaded on <date>"
git -C "$SCRATCH/wt" push origin HEAD:registry-update
```

If the push is rejected, the weekly run has rebuilt the branch since step 2: start again from
step 1.

Append the summaries to the pull request description, under a heading, without replacing what
the workflow wrote:

```sh
gh pr view <n> -R hector-finance/bankdir --json body --jq .body > "$SCRATCH/body.md"
{ echo; echo "## Manual sources"; echo; cat "$SCRATCH"/<src>.md; } >> "$SCRATCH/body.md"
gh pr edit <n> -R hector-finance/bankdir --body-file "$SCRATCH/body.md"
```

Remove the worktree when done: `git worktree remove "$SCRATCH/wt"` and
`git branch -D registry-update` if the local branch isn't otherwise used.

## 6. Report

Tell the user, briefly:

- the PR link and its CI status (`gh pr checks <n> -R hector-finance/bankdir`);
- per source: updated (with the number of changes), already up to date, or still failing and why;
- the code changes needed in a separate PR, if a source is blocked or changed its layout;
- that the PR must be merged before the next Monday run (05:23 UTC), which rebuilds
  `registry-update` from `main` and drops the commits added by hand.
