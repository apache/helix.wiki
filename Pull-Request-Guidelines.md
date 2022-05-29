# Pull Request Checklist
Before you submit a pull request from your forked repo make sure that it meets these guidelines:

- [ ] [Find an existing helix issue](https://github.com/apache/helix/issues) or [create a new helix issue](https://github.com/apache/helix/issues/new/choose). 
- [ ] Mention the issue number in the PR description.  Every pull request should have an associated issue. 
- [ ] The pull request should include tests, either as unit tests, integration tests, or both. 
- [ ] The pull request should include the result of `mvn test` command. See [Pull Request Testing](https://github.com/apache/helix/wiki/Pull-Request-Testing) for more details.
- [ ] [update your fork of helix](https://stackoverflow.com/questions/7244321/how-do-i-update-a-github-forked-repository/7244456#7244456)
- [ ] rebase your feature branch with `git rebase -i upstream/master`
- [ ] resolve all conflicts
- [ ] `git push --force` from your feature branch to cleanly update your PR
- [ ] Add an [Apache License header](http://www.apache.org/legal/src-headers.html) to all new files
- [ ] If the pull request adds functionality, please [add a new helix wiki page](https://github.com/apache/helix/wiki/_new) that details the motivation for and use of the new feature.
- [ ] Make sure that your PR conforms to the [Helix PR Template](https://github.com/apache/helix/wiki/Pull-Request-Description-Template)

#### Tip

Put an "x" between brackets to mark the box checked in the markdown (e.g. `[ ] -> [x]`)