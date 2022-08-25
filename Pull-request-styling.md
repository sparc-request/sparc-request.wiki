### Title

The title of the PR should include the developer's initials and a short title, separated by a dash.

Example: SJ - Fix bug with dashboard protocol search

### Description

Include a short description of what work you are doing and why you are doing it, a link to the pivotal story, and then the story ID in brackets. It should look like this:


***

Currently the protocol search in dashboard is broken and not returning merged protocols. The fix was to update code...(short description of the fix)

[Pivotal Ticket](https://github.com/sparc-request/sparc-request/wiki)

[#123456789]

***


### Labels

After the PR is created you need to apply the appropriate labels to it. The labels applied should be organization (LA Cats, MUSC, etc.), category (bug, specs, enhancement, etc.), and version (v3.10.0 for example. Whatever the current feature branch is). The version label is especially important because it allows us to group stories together for a release.

### Draft PRs

If you are creating a PR and for some reason it is not ready for review, then that PR should be in draft status. Instead of clicking the "Create pull request" button, click the down arrow and select "Create draft pull request". Alternatively if you have received feedback on an existing PR and need to do some more work, you can convert it to draft inside the reviewers section of the PR. 