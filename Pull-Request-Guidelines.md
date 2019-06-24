# Pull Request Guidelines
Before you submit a pull request from your forked repo, check that it meets these guidelines:

* The pull request should include tests, either as unit tests, integration tests, or both. 
* The pull request should include the result of "mvn test" command.
* Please [rebase your fork](https://stackoverflow.com/questions/7244321/how-do-i-update-a-github-forked-repository/7244456#7244456), squash commits, and resolve all conflicts.
* Every pull request should have an associated issue. The issue must be linked in the PR description.
* Add an [Apache License header](http://www.apache.org/legal/src-headers.html) to all new files
* If the pull request adds functionality, please add a corresponding wiki page detailing the motivation and use of the feature.

# Every pull request must contain the following:

### Issues

- [ ] My PR addresses the following Helix issues and references them in the PR title:

(#200 - Link your issue number here)

### Description

- [ ] Here are some details about my PR, including screenshots of any UI changes:

(Write a concise description including what, why, how)

### Tests

- [ ] The following tests are written for this issue:

(List the names of added unit/integration tests)

- [ ] The following is the result of the "mvn test" command on the appropriate module:

(Copy & paste the result of "mvn test")

### Commits

- [ ] My commits all reference appropriate Apache Helix GitHub issues in their subject lines, and I have squashed multiple commits if they address the same issue. In addition, my commits follow the guidelines from "[How to write a good git commit message](http://chris.beams.io/posts/git-commit/)":
  1. Subject is separated from body by a blank line
  1. Subject is limited to 50 characters (not including Jira issue reference)
  1. Subject does not end with a period
  1. Subject uses the imperative mood ("add", not "adding")
  1. Body wraps at 72 characters
  1. Body explains "what" and "why", not "how"

### Documentation

- [ ] In case of new functionality, my PR adds documentation in the following wiki page:

(Link the GitHub wiki you added)

### Code Quality

- [ ] My diff has been formatted using helix-style.xml