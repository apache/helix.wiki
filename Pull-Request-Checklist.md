Before you submit a pull request from your forked repo make sure that it meets these guidelines:

## PR Description

- [ ] [Find an existing helix issue](https://github.com/apache/helix/issues) or [create a new helix issue](https://github.com/apache/helix/issues/new/choose). 
- [ ] Mention the issue number in the PR description.  
- [ ] If adding new functionality include unit tests, integration tests, or both. 
- [ ] Include the result of `mvn test` command in your PR's description. See [📝 Pull Request Testing](https://github.com/apache/helix/wiki/Pull-Request-Testing) for details.
- [ ] Make sure that your PR conforms to the [📝 Helix PR Template](https://github.com/apache/helix/wiki/Pull-Request-Description-Template)

## Branch

- [ ] [update your fork of helix](https://stackoverflow.com/questions/7244321/how-do-i-update-a-github-forked-repository/7244456#7244456)
- [ ] rebase your feature branch with `git rebase -i upstream/master`
- [ ] resolve all conflicts
- [ ] `git push --force` from your feature branch to cleanly update your PR

## Docs
- [ ] Add an [Apache License header](http://www.apache.org/legal/src-headers.html) to all new files
- [ ] If the pull request adds functionality, please [add a new helix wiki page](https://github.com/apache/helix/wiki/_new) that details the motivation for and use of the new feature.

## After Creating PR
- [ ] address reviewer comments and feedback.
- [ ] Leave a final Github comment ([example](https://github.com/apache/helix/pull/2083#issuecomment-1143915362)) on the PR in this format: 

```markdown
This PR is ready to be merged, approved by @reviewer        
Final commit message:
## <Final Commit Subject> (#<IssueNumber>)
<Final Commit Body>
```

- [ ] `git commit --allow-empty -m "<Your PR Title>"` to create one final commit message that Github will use when it squashes your branch to create one squashed commit to be merged into master.

See also the helix [📝 PR Merge Steps](https://github.com/apache/helix/wiki/Pull-Request-Merge-Steps) 

#### Tip

Put an "x" between brackets to mark the box checked in the markdown (e.g. `[ ] -> [x]`)