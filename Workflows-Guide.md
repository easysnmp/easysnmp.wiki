Workflows should always be designed to run only when specific conditions are met in order to minimize wasted CI/CD minutes. While there is no limit to the number of steps we allow per job, we should always aim to combine steps into single actions where possible.

# Current Workflows

## tests.yml

Tests are run when changes to `*.{py,c,h}` source files are detected. Builds for all supported Python versions and operating systems, where possible, are completed.

### `check-source-changes`

Determines if any files relevant to the running code, CI/CD pipeline, or packaging instructions are changed. If not, the rest of the jobs are skipped.

### `build-and-test`

Sets up the build environments for Linux and macOS operating systems with Python versions 2.7 and 3.5-3.10. Our custom `brew` bottle is used to avoid issues regarding internal `snmpd` exceptions for macOS that would otherwise trigger false test failures.

Linux with Python 3.10 is responsible for performing a Valgrind check to ensure that we are not incurring any memory leaks.

Uploads all built wheels, Valgrind output, and pytest results as artifacts.

### `comment-coverage`

Downloads the pytest results and creates a comment on the commit/merge request with summarized totals.

### `comment-valgrind`

Downloads the Valgrind output and filters for blocks where memory is (in)directly leaked. Creates a comment on the commit/merge request with summarized totals.

## build.yml

These are run when a new release is created or when `actions` and `actions-test` have new pushed commits (for verifying valid job steps).

### `linux-wheels`

Builds Linux wheels and converts `*linux_x86_64.whl` files to `*manylinux*.whl` for compliance with uploading to PyPI. Creates the source distribution tarball. Uploads all contents of `./dist/` as artifacts.

### `macos-wheels`

Builds macOS wheels with the oldest macOS version supported as possible (e.g. 10.9). `CIBW_BEFORE_BUILD_MACOS` is set to pre-build the source code so that an `interface.so` file exists for `setup.py` to find when adjusting/fixing the library links. Uploads all contents of `./dist/` as artifacts.

### `publish-wheels`

Downloads artifact files from previous jobs and publishes them to PyPI. Also adds them to the Github Release.

If a `release` event is not the trigger, packages will be uploaded to the https://test.pypi.org/legacy/ URI instead, and the step for adding the packages to the Github Release will be skipped.

# Documentation Workflow

Documentation is published on readthedocs.org. Automation has been configured there to only build new documentation for the following:

* New tags that adhere to SymVer syntax
* Pushes to the `master` branch

Github Actions for building and publishing documentation is not desired at this time.