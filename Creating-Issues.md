We encourage everybody on a project to create issues while working on a project. We want to be sure to capture any good ideas or problems as early as possible in the issue queue.

## Before writing an issue

Search the issue queue for any relevant existing issues that already document the feature or problem. Someone may have beat you to the punch! If you have additional information to add to the existing issue, post a comment.

## Authoring an issue

- Take special care when writing the issue title such that it can summarize the work to both technical and non-technical users.
- Do not label or assign the issue. The project manager is responsible for monitoring the issue queue "inbox", labeling and assigning issues as necessary.

### Testing instructions

- All issues should include steps for how the completed work will be tested. This should be updated with more detail as the issue gets more specifics about how it will be implemented. 
- After development is complete and [a PR is created](https://github.com/Colibri-code/monkeyscloud/wiki/Pull-Requests#creating-a-pull-request) the developer should go back and follow the testing instructions on their work that was deployed to Probo.CI and update testing steps as needed before assigning to the PM for QA.
- It is recommended that testing steps be written in a Behat style syntax so that automated tests can more easily be written.

### Bug reports

When documenting a problem, always be as specific as possible so that a developer can quickly locate or reproduce it.

- Add relevant URL
- Add a screenshot
- Quote any relevant warnings or errors that appear

Note that the default GitHub "bug" issue label is not used by Colibri Code since it does not provide actionable information and has connotations that can unnecessarily concern clients.

# Reviewing issues

Before slating and assigning an issue:

- Revise the title as necessary to improve finding and allocating issue in sprints
- Ensure that there are clear criteria for the completion of the issue. If an issue is not completable in a sprint, it should be converted to a [user story](/Colibri-code/monkeycloud/wiki/User-stories) or broken up into smaller separate issues.
- Use checkboxes (subtasks) to help developers track progress on more complicated issues. Note that these checkboxes indicate local development progress and will be marked completed prior to QA/code review. 


