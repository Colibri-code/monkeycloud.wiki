Pull requests are used to facilitate code review, trigger CI builds, and merge feature branches. Many people associate GitHub pull requests with forked repositories, but GitHub also supports a [shared repository model](https://help.github.com/articles/about-collaborative-development-models/) for using pull requests to merge branches within a single repository. Colibri code projects typically use this shared repository approach.

Comments in a pull request should be treated as ephemeral. All discussion that occurs on a pull request thread should concern changes necessary to get the work merged into the development integration branch (`develop`). Any other pertinent information, such as manual deployment steps, should be posted in the issue instead. Information contained in issues is more visible to project managers and other developers since pull requests are aggregated separately and not tracked by milestones and state labels.

## Creating a Pull Request

When a feature branch is ready for QA and code review:

1. Push the feature branch to the GitHub repository
2. Navigate to the Pull Requests tab (`/pulls`) and press the _New pull request_ button
3. Below _Compare and review just about anything_, you should see the recently pushed feature branch. Click the link to compare changes. The `develop` branch should automatically be set to the base branch.
4. Click _Create pull request_
5. Enter the corresponding issue number, e.g. "#123" in the pull request _Leave a comment_ text area. This creates a back-reference link and status icon from the issue to the pull request. You may leave the title unchanged or alter as you see fit. Additional comments can be added to the description, but the issue is typically a better place for this information.
6. Click _Create pull request_ to submit
7. Wait for Probo to create an environment and [test your work](https://github.com/Colibri-code/monkeyscloud/wiki/Creating-Issues#testing-instructions) to make sure that it deployed properly.
8. Copy the Probo environment URL (including path, if relevant) and paste it as a comment in the issue, e.g.  
  `QA: https://6f35594d-3b24-4796-b16c-eab762f349b4--pr-388.probo.build/theme/pattern-lab/public/?p=organisms-header`
9. Change the corresponding issue state label to _Feature QA_ and reassign it to the project manager or appropriate user.

For more information on creating pull requests, see:
https://help.github.com/articles/creating-a-pull-request/

### One Pull Request per Issue

**Avoid creating more than one feature branch or pull request for an issue.** Multiple pull requests can cause an issue to be deployed to different environments and thereby be in different states at the same time.

## QA/Code Review

All feedback from feature QA should be posted on the issue.

When an issue passes QA, the _**3B - Code review**_ is added and it is assigned to the lead developer.

If an issue does not pass QA, the _**2 - Code**_ state label is restored and the issue is reassigned to the developer.

## Closing a pull request

The pull request is closed and all work on an issue ceases after merging into the development integration branch (`develop`). Instead, a new issue is created for any fixes or clean-up.