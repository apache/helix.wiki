# Pull Request Guidelines
Before you submit a pull request from your forked repo, check that it meets these guidelines:

* The pull request should include tests, either as unit tests, integration tests, or both. 
* The pull request should include the result of "mvn test" command. See [Pull Request Testing](https://github.com/apache/helix/wiki/Pull-Request-Testing) for more details.
* Please:

1. [update your fork of helix](https://stackoverflow.com/questions/7244321/how-do-i-update-a-github-forked-repository/7244456#7244456)
2. rebase your feature branch with `git rebase -i upstream/master`
3. resolve all conflicts
4. `git push --force` from your feature branch to cleanly update your PR

* Every pull request should have an associated issue. The issue must be linked in the PR description.
* Add an [Apache License header](http://www.apache.org/legal/src-headers.html) to all new files
* If the pull request adds functionality, please add a corresponding wiki page detailing the motivation and use of the feature.

# Every pull request must conform to the following template:
[Pull request template](https://github.com/apache/helix/wiki/Pull-Request-Description-Template)

Tip: Put an "x" between brackets to mark the box checked in the markdown (e.g. [ ] -> [x])