# Reset `main` to one commit

Use this once Andrew is satisfied the site is stable. This rewrites the existing [GitHub repository](https://github.com/AndroidDoctorr/androiddoctorr.github.io) in place, keeping its URL and settings. It replaces `main` with one new parentless commit whose files are identical to the approved snapshot. It does not repair Pages settings or erase all copies of past commits.

## 1. Pick and verify the snapshot

- On local `main`, commit the exact files you want to keep. Include the Pages workflow, lockfile, and intended docs. Check `git status --short --branch`; uncommitted and ignored files **won't** be in the new root. Save any local work you want to keep separately. Keep the old clone private until the cutover is verified.
- Run the build, lint, and preview checks in the [deployment guide](deploy-github-pages.md). Confirm `origin` points to `https://github.com/AndroidDoctorr/androiddoctorr.github.io.git`. If anyone else pushes to this repo, coordinate a pause so nothing gets lost.
- Run `git ls-remote --heads --tags origin` to list branch and tag names and tips, without looking through their history. Resetting `main` leaves all other branches and tags untouched. Decide which, if any, to retire so they don't continue pointing to old commits. Check whether rules on `main` block force pushes; arrange temporary permission only if needed and restore the rule afterward.

## 2. Create and inspect the new root locally

Run this in PowerShell from the approved working copy. It makes a new commit object but does not yet update any branch or change your working files.

```powershell
if ((git branch --show-current) -ne 'main') { throw 'Switch to the approved main branch first.' }
if (git status --porcelain) { throw 'Commit or set aside local changes first.' }

git fetch --no-tags origin refs/heads/main
if ($LASTEXITCODE -ne 0) { throw 'Could not fetch origin/main.' }
$oldTip = git rev-parse --verify FETCH_HEAD
if ($LASTEXITCODE -ne 0) { throw 'Could not record the remote main tip.' }

git merge-base --is-ancestor $oldTip HEAD
if ($LASTEXITCODE -ne 0) { throw 'The approved snapshot does not contain remote main. Stop and reconcile it.' }

$tree = git rev-parse --verify 'HEAD^{tree}'
if ($LASTEXITCODE -ne 0) { throw 'Could not read the approved file tree.' }
$newTip = git commit-tree $tree -m 'Initial commit: TorrOS portfolio'
if ($LASTEXITCODE -ne 0) { throw 'Could not create the new root.' }

if ((git rev-list --count $newTip) -ne '1') { throw 'New history is not a single commit.' }
if ((git rev-parse "${newTip}^{tree}") -ne $tree) { throw 'The new root has different files.' }
$newTip
```

Git uses your configured author identity for the new commit. If GitHub requires signed commits, sign the new root with `git commit-tree -S` and repeat the same checks.

## 3. Replace the remote branch

When ready, run this from the same PowerShell session with the two recorded commit IDs:

```powershell
if (-not $oldTip -or -not $newTip) { throw 'Run the preparation steps first.' }
git push "--force-with-lease=refs/heads/main:${oldTip}" origin "${newTip}:refs/heads/main"
if ($LASTEXITCODE -ne 0) { throw 'Push rejected. Resolve the cause before trying again.' }
git ls-remote --exit-code origin refs/heads/main
```

The reported `main` tip should match `$newTip`. The explicit lease rejects the push if someone updated remote `main` after the fetch. If it rejects, stop and account for that update. Don't replace the lease with plain `--force` or rerun blindly. If a branch rule rejects the push, resolve that rule and rerun the preparation before proceeding.

## 4. Verify and start fresh

1. Check that the [Pages workflow](https://github.com/AndroidDoctorr/androiddoctorr.github.io/actions) deployed the new commit. Run it manually from `main` if it did not pick up the push. Check the live site and domain before retiring the old working copy.
2. From the parent directory, clone into a **new folder** and verify that the checked-out `main` has one commit:

   ```powershell
   git clone --branch main --single-branch https://github.com/AndroidDoctorr/androiddoctorr.github.io.git my-site-clean
   git -C my-site-clean rev-parse HEAD
   git -C my-site-clean rev-list --count HEAD
   ```

3. If you're retiring other refs, delete only the specific branches or tags you've decided to remove, after confirming they aren't needed by a release or workflow. Examples: `git push origin --delete old-branch` and `git push origin --delete refs/tags/old-tag`. Recheck with `git ls-remote --heads --tags origin`. Keep the old clone out of the publishing workflow; do not merge or push its old branches back into the new history. Anyone else with a clone should switch to a fresh one.

If exposure is later confirmed, rotate or revoke any affected credentials. Old commits may still exist in forks, clones, pull request refs, caches, and release or build artifacts. A branch rewrite is not a purge; see [GitHub's sensitive-data removal guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) if you need to address those copies.
