# Release Tooling

This document details the release process for ArcticDB. 
ArcticDB is released onto [PyPi](https://pypi.org/project/arcticdb/) and [conda-forge](https://anaconda.org/conda-forge/arcticdb).

# Automated Releases
_Only releases to PyPi and Github. Conda releases are still manual. Refer to [manual conda release](#2-update-conda-forge-recipe)_
## Release Flow
1. **New Release Branch Creation:**
   - Triggered with a new release.
   - Determines version bump based on PR labels.
   - Creates a new release branch accordingly.
2. **Release Candidate Updates:**
   - Every push to a release branch triggers an RC version release -- currently these have the `+man` suffix and should only be released on Github and Man (not pypi).
   - RC versions are incremented sequentially.
3. **Stable Release Deployment:**
   - Scheduled workflow releases the current release branch as the latest stable version.
   - Currently scheduled for `every Monday 00:00 UTC`. Check [the cron schedule](https://github.com/man-group/ArcticDB/blob/master/.github/workflows/automated_release.full_version_cron.yml#L5)

## Workflows details

### 1. **Creating a New Release Branch**
**Workflow:** [automated_release.create_release_branch.yml](https://github.com/man-group/ArcticDB/actions/workflows/automated_release.create_release_branch.yml)

- Runs when doing a new full release. (Same schedule as full release: [schedule](https://github.com/man-group/ArcticDB/blob/master/.github/workflows/automated_release.full_version_cron.yml#L5).)
- Calculates the version number based on labels (`patch`, `minor`, `major`) from pull requests since the latest release branch cutoff.
- Creates a branch with that number as name. (e.g. `5.3.2`). Branches with this pattern X.Y.Z are protected so they can't be created manually.
- Releases new branch as `X.Y.Z+man0` (Runs [Tag and Release](https://github.com/man-group/ArcticDB/actions/workflows/tag.yml) Github Action)
- Workflow can be triggered manually.

### 2. **Release Candidate Versioning**
**Workflow:** [automated_release.rc_version.yml](https://github.com/man-group/ArcticDB/actions/workflows/automated_release.rc_version.yml)

- Runs on every push to a release branch. (any branch in the form of `X.Y.Z`)
- Calculates a new release candidate (RC) version with an incremental suffix (`+man1`, `+man2`, etc.).
- Creates a release with that version (Runs [Tag and Release](https://github.com/man-group/ArcticDB/actions/workflows/tag.yml) Github Action)

### 3. **Full Version Release**
**Workflow:** [automated_release.full_version_cron.yml](https://github.com/man-group/ArcticDB/actions/workflows/automated_release.full_version_cron.yml)
- Runs on a [scheduled basis](https://github.com/man-group/ArcticDB/blob/master/.github/workflows/automated_release.full_version_cron.yml#L5).
- Creates a release from the current "release branch"* with its name as the version number and labels it as the latest. (By using the [Tag and Release](https://github.com/man-group/ArcticDB/actions/workflows/tag.yml) Github Action.)
- Workflow can be triggered manually.

\* current "release branch" is calculated by taking the latest released Release Candidate `+man` and stripping the `+man` part
## Notes
- Check https://github.com/man-group/ArcticDB/pull/2174 for initial implementation and short demo

***

# Manual releases
## 0. Check Internal Tests and Benchmark Results

- Check Man Group's internal tests against the release candidate. See "ArcticDB Support Process" internal wiki page.
- Check [Air Speed Velocity](https://asv.arcticdb.io/) for any regressions.

## 1. Create a new tag

Navigate to the [Tag and Release](https://github.com/man-group/ArcticDB/actions/workflows/tag.yml) Github Action.

Click `Run Workflow` on the right hand side.

> [!IMPORTANT]  
> **Release candidate, full release, or hotfix?**
>
> If preparing a release for a new _major_ or _minor_ version ([SemVer versioning](http://semver.org)),
create a pre-release version (X.Y.ZrcN).
>
> If preparing a release for a new _patch_ version, create a full release (X.Y.Z).
>
> If there is an outstanding release candidate (look [here](https://pypi.org/project/arcticdb/#history))
and no issues have been found, promote the release candidate to a full release (X.Y.Z).
>
> Run `ArcticDB/docs/mkdocs/docs/technical/release_checks.py` against a release candidate before promoting it to a full release.

If creating a new release off master:
1. Type in the new version number eg `1.6.0` or `1.6.0rc0`.
2. Click `Run workflow`.

If promoting a pre-release:
1. Type in the new version number eg `1.6.0`
2. Select the workflow off the source tag (e.g. `1.6.0rc0`)
3. Click `Run workflow`

If creating a patch release:
1. If this is the first patch for this version you must create a branch of the version tag named `X.Y.x`. For example, the patch branch for version `4.3.0` must be named `4.3.x` and be branched out of tag `v4.3.0`. All further patch versions must be released using that branch.
2. Make your patch changes and open a PR to merge into `X.Y.z`.
3. Later when running running the `Tag and Release` workflow you must specify the `X.Y.z` branch in the `use workflow from` field.

The [build will now be running for the tag.](https://github.com/man-group/ArcticDB/actions/workflows/build.yml)

## 2. Update conda-forge recipe

A new release on conda-forge is made by creating a Pull Request on the feedstock: [`conda-forge/arcticdb-feedstock`](https://github.com/conda-forge/arcticdb-feedstock).

For more information about conda-forge release process and feedstocks' maintenance,
see [this section of the documentation of conda-forge](https://conda-forge.org/docs/maintainer/updating_pkgs.html).

If you have created a tag for a release on ArcticDB's repository, [`regro-cf-autotick-bot`](https://github.com/regro-cf-autotick-bot)
might already have opened a Pull Request to create a new release.
You can push commits to this PR or alternatively create a new PR to release a version.

> [!IMPORTANT]
> **Do not commit directly to the feedstock repository.**
> Commits to the repository release new versions to conda-forge. Instead, changes **must** be made
via personal forks or via the PR created by the [`regro-cf-autotick-bot`](https://github.com/regro-cf-autotick-bot) as mentioned above.
>
> If publishing a normal release, you **must** create two pull-requests due to some users' constraints
> (see the description of the introduction of the `libevent-2.1.10` branch in
> [this PR](https://github.com/conda-forge/arcticdb-feedstock/pull/64) for more context):
>  - one pull request which branches from `main` and merge the created PR into the `main` branch.
>  - one pull request which branches from `libevent-2.1.10` and merge the created PR into the `libevent-2.1.10` branch.
>
> If publishing a release-candidate, you **must** branch from `rc` and merge the created PR into the `rc` branch.

Do the following for each PR:
1. [Fork `arcticdb-feedstock`](https://github.com/conda-forge/arcticdb-feedstock/fork) (Untick the option to just copy `main`.)
2. Create a branch of the base branch for your case (see above)
3. Change [`recipe/meta.yaml`](https://github.com/conda-forge/arcticdb-feedstock/blob/main/recipe/meta.yaml)
to update the following pieces of information:
    - `version`, pointing to the tag created in step 1
    - `sha256sum` of the source tarball. In order to get this [download](https://github.com/man-group/ArcticDB/tags) the release tarball from GitHub. Then in a terminal (or GitBash on Windows) run:
`sha256sum ArcticDB-x.y.z.tar.gz`.
    - the build number (i.e. `number` under the `build` section) to `0`
    - the dependencies if they have changed since the last version in:
      - [`setup.cfg`](https://github.com/man-group/ArcticDB/blob/master/setup.cfg) (you can look at the diff like e.g. `git diff tags/v4.3.2rc2 tags/v4.4.0rc1 -- setup.cfg`)
      - [`environment_unix.yml`](https://github.com/man-group/ArcticDB/blob/master/environment_unix.yml)
4. Push on your fork and create a PR to the feedstock targeting the base branch on `conda-forge/arcticdb`
5. Rerender the feedstock's recipe to create Azure CI jobs' specification for all variants of the package 
   This can be done by posting a comment on the PR with the following content `@conda-forge-admin, please rerender`

Example pull-requests:
 - for normal release:
     - [the PR used to publish `4.0.0` which targets `main`](https://github.com/conda-forge/arcticdb-feedstock/pull/67)
     - [the PR used to publish `4.0.0` which targets `libevent-2.1.10`](https://github.com/conda-forge/arcticdb-feedstock/pull/68)
 - for a release candidate: [the PR used to publish `3.0.0rc1` with targets `rc`](https://github.com/conda-forge/arcticdb-feedstock/pull/55)

## 3. Release to PyPi

The GitHub Actions "Build and Test" job kicked off automatically at the end of step 1 will wait on approval to deploy to PyPi. Navigate to the `Deployments -> ProdPypi`. Find the deployment click the three dots -> `View Workflow Run -> Publish -> View Pending Deployments` and approve it.

If there is a problem with this final step of the workflow, e.g. with our node script, then it is possible to run the `publish.yml` workflow manually. Go to the [Publish to Pypi](https://github.com/man-group/ArcticDB/actions/workflows/publish.yml) workflow -> Run Workflow -> Set "Use workflow from" to your tag, "envrionment" to `ProdPypi`, and "run_id" as the number from the previous Build and Test workflow which failed under the `publish` step, e.g. `7210804495` for `https://github.com/man-group/ArcticDB/actions/runs/7210804495/`. This will publish the artifacts from the failed Build and Test workflow to PyPI.

## 4. Release to Conda

Merge the PR created in step 3.

It will build packages, [pushing them to the `cf-staging` channel before publishing them
on the `conda-forge` channel for validation](https://conda-forge.org/docs/maintainer/infrastructure.html#output-validation-and-feedstock-tokens).

Packages are generally available about half an hour after the CI completes on `main`.

You can search for your package to see if it has been published with:

```
mamba search 'conda-forge/label/arcticdb_rc::arcticdb==4.1.0rc0'  # RC
mamba search 'conda-forge::arcticdb==4.0.0'  # Normal
```

## 5. Create Branch for new Minors/Major
If this is new minor or major (e.g. 2.0.0) or a minor (e.g. 1.5.0) off-master create a branch `X.Y.x` off the release tag. This is to ensure that the next patches are on top of the previous version. You should do this for release candidates. 

(This way if a release candidate (e.g. `1.5.0rc0`) needs trial before promotion, we can fix potential bugs in the branch without having to pause non related dev merges to master.)

## 6. Update the BSL conversion table

If you are releasing either a major (e.g. 2.0.0) or a minor (e.g. 1.5.0) version, update the license conversion
schedule table [in the readme](https://github.com/man-group/ArcticDB/blob/master/README.md).

The conversion date will be two years from when the release is [published on GitHub](https://github.com/man-group/ArcticDB/releases/). This is not required if you are releasing a patch release.

## 7. Docs

To release the docs,
- Create a tag `v<x.y.z>-docs` where `<x.y.z>` stands for Arctic's version.

```
version=v<x.y.z>
git fetch --tags
git checkout $version
git tag $version-docs
git push origin tag $version-docs
```

- Run the [Docs Build action](https://github.com/man-group/ArcticDB/actions/workflows/docs_build.yml) for your new tag. Use the dropdown to select which branch's workflow files to use (typically `master`). Input the number of the release (e.g. `5.1.2`)  
If this is the latest stable release of ArcticDB (i.e. not a backport) then also tick `latest`.
Tick `Push the built docs to the docs-pages branch on github` box unless you are testing the docs build. Normally you would tick this, because the publish action reads from there.

See the [Docs README](https://github.com/man-group/ArcticDB/blob/master/docs/README.md) for more information.

## 8. Release Notes

Only do this for normal releases, not release candidates.

After the PyPi release, draft release notes will appear [here](https://github.com/man-group/ArcticDB/releases/).

Edit them and take particular care to announce API changes and describe important new features and
bugfixes. Share the draft internally to allow the PR submitter to amend if necessary.
When satisfied, decide whether to tick "set as latest release", and press publish.

Then copy the notes and announce the release in Slack, in the ArcticDB #general channel and the
Man Group #arcticdb-announcements channel.

# Dealing with bad releases

**Note** - instructions in this section are only to be followed if a broken build has been released.
This section can be ignored under normal circumstances.

## Conda-forge

Conda-forge packages are immutable. As a result, packages cannot be removed entirely.

[They can, however, be marked as `broken`.](https://conda-forge.org/docs/maintainer/updating_pkgs.html#removing-broken-packages) 
This adds a new label to the package, `broken`. 
Packages with the `broken` label must be installed via a special channel (`conda install -c conda-forge/label/broken`) and thus for most users won't be visible. 

To mark an ArcticDB package as broken:

1. [Find all existing files for the given version](https://anaconda.org/conda-forge/arcticdb/files?version=1.6.0rc0&channel=main)
2. Create a PR that adds a new file listing every file to be marked as broken. [Here's an example](https://github.com/conda-forge/admin-requests/pull/765).
3. Wait for someone from the Core team to merge the PR.

Files marked as broken can be [unmarked](https://github.com/conda-forge/admin-requests/blob/8e96f704c21ac6f1e45147ca395f9ecc8c65f310/examples/example-not-broken.yml#L2) afterward.

# Hotfix Process

If hotfixing an existing release (or pre-release) then branch off the previously-released tag, apply the necessary changes
(cherry-picking from master if commits are on master), and run the "Tag and Release" job.

1. Type in the new version number eg `1.6.1` (or `1.6.0rc2` as an example of a pre-release version)
2. Select the workflow off the source tag (e.g. `1.6.0` or `1.6.0rc1`)
3. Click `Run workflow`.

Then follow the steps in the main part of this document for 2 downwards as usual.