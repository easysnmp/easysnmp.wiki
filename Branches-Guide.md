# Official Branches

* `master` - Official/stable release. Only `actions` and `test` branches should target this for Pull/Merge Requests. Protected against force pushes.
* `test` - Pre-staging branch. All Pull/Merge Requests should target this branch.
* `actions` - Official branch for approved Github Actions. Technically is used as a staging point for testing/reviewing CI/CD workflows to ensure they execute without error.
* `actions-test` - Testing branch for Github Actions. May be removed in the future as it currently allows `git push --force` which is not desirable as a shared branch.

# Naming Convention

To prevent cluttering the branches listing, long-term branches should ideally be named with:

* `feature-*`: Major requested features that significantly alter EasySNMP's functionality, underlying code structure, dependencies, or project structure. The `*` shall be replaced with the name of the feature being added
* `bug-*`: Complicated or elusive bugs that cannot be fixed in the short-term. The `*` shall be replaced either with a name suited/decided for the bug or an issue number that it intends to resolve/close when merged.
