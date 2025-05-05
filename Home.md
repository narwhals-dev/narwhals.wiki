# Release process

## Pre-requisites

In order for this process to work, you should clone Narwhals locally using ssh.

Then, run verify that you see the following output if you run `git remote get-url upstream`:
```console
$ git remote get-url upstream
git@github.com:narwhals-dev/narwhals.git
```

If not, then you should first do
```bash
git remote add upstream git@github.com:narwhals-dev/narwhals.git
```

## Fetch the latest changes

After you've merged everything you'd like to include, please make sure you're up-to-date with
upstream/main:
```
git checkout main
git fetch upstream
git reset --hard upstream/main
```

## Release process

Let's suppose we're doing a minor release, and are releasing Narwhals version 1.30.0. Examples will refer to that version.

1. Check that the cuDF tests pass (this takes ~3 minutes). You can do this by running this Kaggle notebook: https://www.kaggle.com/code/marcogorelli/narwhals-pre-release-test-cudf and verifying that the tests are all green. If they are not, please post in Narwhals Discord so they can be fixed up.
2. Check that the PySpark tests pass: `pytest --constructors=pyspark`. If they don't, please post in Narwhals Discord or open an issue so they can be fixed up.
3. Copy/fixup the release notes: go to https://github.com/narwhals-dev/narwhals/releases, click "edit" on the latest (draft) release notes.
   If anything needs fixing up (e.g. adding missing labels to closed pull requests), you can do so now. Once you're done, copy all the content, and paste it somewhere. You'll need this later.
4. Make sure that `bump-version` branch doesn't appear in https://github.com/narwhals-dev/narwhals/branches - if it does, delete it.
5. Make a new `bump-version` branch: `git checkout -b bump-version`
6. Run `python utils/bump_version.py patch`. Replace `'patch'` with either `'minor'` or `'major'`, depending on by how much you want to
   bump the version. In general:
   - If you're doing a scheduled Monday release, use `'minor'`
   - If you're doing an emergency mid-week release to patch a serious issue, use `'patch'`
7. Open a pull request from `bump-version` to `main`. To do this, go to https://github.com/narwhals-dev/narwhals/pulls, click
  "new pull request", and open a pull request from `bump-version` to `main`. Set the "release" label.
8. Wait a few minutes, until a new release appears in https://github.com/narwhals-dev/narwhals/releases with empty release notes. Its title will be something like `v1.30.0`.
9. Go to the latest release in https://github.com/narwhals-dev/narwhals/releases (the one without any release notes). You should see something like "Narwhals Unreleased" in draft (with full release notes), and something like v1.30.0 as published (without any release notes). Copy the "Narwhals Unreleased" release notes into the v1.30.0 release notes, and amend the title to be of the form `"Narhwals v<version goes here>"`, e.g. `Narwhals v1.30.0`. **Do not click "publish" on the "Narwhals Unreleased" notes**. You should instead see a button that says "Update release notes" - press that.
10. After you've updated the release notes, merge the PR from `bump-version` to `main`.

NOTE: if you see a message like `bypassed rule violations`, don't worry about it - we block people from creating tags (as they
trigger releases) so if you see it, it's because you have permission to bypass that rule 😇 