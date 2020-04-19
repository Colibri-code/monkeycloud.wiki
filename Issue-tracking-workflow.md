![![GitHub Workflow diagram](http://www.colibricode.com/wp-content/uploads/2020/04/git-devops-workflow.png)]

## State labels

State labels are typically used sequentially in a sprint to indicate the environment and condition of work related to a given issue.

- **0 - Backlog** – All issues not ready for work
- **1 - Slated** – Any issue that is ready for work. If you are looking for more work, check for unassigned issues here. Assign it to yourself and maybe check in with whoever created it to make sure it makes sense for you to work on it.
- **2 - Code** - Work has been started and is in progress. Assigned to the developer working on the task or whoever has the next action.
- Create pull request (see [Pull Requests](/Colibri-code/monkeyscloud/wiki/Pull-Requests))
  - **3A - Feature QA** - Work is ready for review. Document steps necessary to test in the issue in a comment and assign it to the PM or whoever can best QA the expected outcome.
  - **3B - Code review** - Work is complete and ready for a developer to review. Typically, the issue is then assigned to the lead developer. Occasionally, it is helpful for another developer or stakeholder to review the changes. It is not necessary to assign or label the associated pull request.
- **4 - Dev queue** - Work is merged to development branch on GitHub but not yet deployed to the hosting repository.
- **5 - Dev** - Work is deployed on mainline branch on development site. It is spot-checked at the discretion of tech lead or PM for successful integration.
- **6 - Test queue** - Work is awaiting deployment to the Test environment
- **7 - Test QA** - Client and content integration testing _(Assign to PM/PO for this step)_
- **8 - Live queue** - Approved by client and ready to release to Prod
- **9 - Live QA** - Notify the client and get final "sign off" before closing _(Assign to PM/PO for this step)_

### Closing state labeled issues

Do not close issues with state labels. The project manager will close them once they are approved by the client. PM will review specific development tasks as a Project Owner level "code review" just to see what is being done and make sure it basically works. Final sign off will be done on the user stories.

## Deployment

Formal deployments are made to the staging and production environments. Deployment issues are used to facilitate and log this process.

[Read more about Deployments](/Colibri-codes/monkeyscloud/wiki/Deployments)

## Hotfixes

Hotfixes are treated as a special case of workflow and priority. Think of hotfixes as a way for work to get the VIP treatment and cut to the front of a line to get onto production. Any kind of work that can be managed in a single issue can be treated as a hotfix, but typically it is a security update or critical bug fix.

[Read more about Hotfixes](/Colibri-codes/monkeyscloud/wiki/Hotfixes)

## Content

Occasionally, developers are tasked with work that does not involve code or configuration, but content that resides in the database. Examples of content-related work are adding menu items, altering an image in a custom block, or revising taxonomy terms. Since these changes do not exist in the git repository, they do not move across environments following the state labels described above. State labels should not be used to indicate status for this work. Instead, they are made directly to the canonical database. This can be the production database or the staging site database, during a content freeze. 

## Thoughts on Future Changes to Workflow

Current projects (Synchronoss, NISO, EDC CB) will provide insights on new ideas on amending workflow. Thoughts on workflows will be contained w/i respective project WIKIs. Assessment of those projects will contribute to new ideas on Colibri code's issue tracking workflow. 