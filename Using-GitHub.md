Once upon a time, a Drupal site would be built entirely as a single instance on a development server. Custom code could be FTP'd to the server from a local clone of the site, but all configuration, design changes, and content entry happened directly on the same development site. All of this work, therefore, took place in a state of semi-simultaneity and was then moved into a state of production at the end of one long, nerve-wracking weekend, which resulted in the developers calling in late the next day. The software was brittle, the developers were bitter, and life was nasty, brutish and short.

Enter version control. As project complexity has grown, both in terms of a number of features and team size, it has become necessary to track the state and location of work as it moves across various site instances and environments on a per-issue basis.

To manage code sprints with work moving across multiple environments, we use the following types of GitHub labels:

- State
- Deployment
- Hotfix
- Content