## Deployment issues

At the beginning of each code sprint, two issues should be created and tagged with the **_deployment_** label. These issues will be used to document steps necessary for deploying the code merged to the `develop` branch during the sprint to the staging and production sites.

When an issue has an external dependency or has a manual change that is too impractical to script:

1. Document the manual steps in a comment on the issue
2. Apply the **_manual deployment_** label to the issue
3. Locate the deployment issue(s) for the sprint
4. Add a new subtask (markdown checkbox) to the deployment issue(s) and link to the issue comment created in step #1 documenting the manual steps.

### Closing deployment issues

When all of the steps detailed in a deployment issue or complete, it should be immediately closed by the assigned user.

## Hotfixes

Hotfixes are often labeled with a sprint milestone to increase their visibility, but they are deployed independently of the milestone release. Hotfixes do not use sprint deployment issues. Instead, add the subtasks for the deployment as a comment to the hotfix issue.

[Read more about Hotfixes](https://github.com/Colibri-code/monkeyscloud/wiki/Hotfixes)