# Prepare master for release

These steps should be undertaken on the master branch:

1. Update the project changelog (CHANGES.rst in the repo root) and change "unreleased" next to your intended release to the current date in YYYY-MM-DD format.

2. Open a PR and merge the above changes to master.

3. GitHub actions should have noticed the updates to master.  Ensure that the CI jobs pass before proceeding.

# Run tests on our consuming packages

Once the release branch is situated, it's a good idea to confirm that our release candidate doesn't break the following test suites:

- [jwst](https://github.com/spacetelescope/jwst) unit tests
- [jwst](https://github.com/spacetelescope/jwst) regression tests
- [romancal](https://github.com/spacetelescope/romancal) unit tests

# Create the release tag

The following steps assume that the spacetelescope remote is named "upstream".

1. Fetch upstream, checkout upstream/master, and inspect the log to ensure that no commits have snuck in since your changelog updates:

```
$ git fetch upstream
$ git checkout upstream/master
$ git log
```

At this point, you should be ready to tag.

1. Create an annotated tag with a name that matches your intended release:

```
$ git tag -a a.b.c -m "Tagging a.b.c release on master"
```

2. Push the new tag to the upstream remote:

```
$ git push upstream a.b.c
```

# Publish the package

## Publish to GitHub releases

1. Visit the stpipe repository's [releases page](https://github.com/spacetelescope/stpipe/releases).  You should see the new tag for your release version listed at the top, without a link or description.

2. Click [Draft a new release](https://github.com/spacetelescope/stpipe/releases/new).

3. Select the existing tag, and title the release the same as the tag (i.e., a.b.c).

5. Press the `Publish release` button.

## Confirm pypi publish

The repo is configured with an action that should publish the package to pypi when the release is created.  After a few minutes, confirm that you're able to install the new version using pip:

```
$ pip install stpipe==a.b.c
```
