This page documents the steps for deploying changes to the production MoodyTunes environment.

## 1) Create pull request from master to production

The first step is to merge the changes from the master branch into the production branch. Our provisioning configuration is set to use the production branch as the target for deploying to our production server. This allows us to merge many changes into the master branch to have a somewhat CI workflow separate from the code we push to production. The pull request should have the `[RELEASE]` label to easily track our releases, and the `[cradel]` label if there were any changes made to the cradle repository since the last deploy. The pull request should follow this template:

```
Title: RELEASE yyyy-mm-dd

Description:

ISSUES

- Bulleted list of issues that were completed as part of this deploy
- Should contain a reference to the issue number and the title of the issue

MISC

- Bulleted list of PRs that did not have a ticket assigned
- Should contain a reference to the PR and the title of the PR

CRADLE

- Bulleted list of cradle changes that would be applied with the deploy
- Should be a brief description of the change and a link to the PR/Issue related to the change

DEPLOYMENT NOTES

- Checklist of actions to take before, during, or after the deploy
- Should contain the exact scripts/commands/actions to take along with the deploy
```

