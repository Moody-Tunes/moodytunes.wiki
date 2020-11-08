This page documents the steps for creating a release to deploy changes to the production MoodyTunes environment.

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

APPS TO DEPLOY

- Bulleted list of applications that should be deployed with this release
- `mtdj`, `elk`, and `db` are our applications for MoodyTunes

DEPLOYMENT NOTES

- Checklist of actions to take before, during, or after the deploy
- Should contain the exact scripts/commands/actions to execute along with the deploy
```

Verify that all the checks have passed before merging the PR into the production branch.

## 2) Tag cradle master branch with release tag

Once the production branch has the code to be deployed, the next step is to create a tag for the master branch of cradle to represent the cradle code being used in the deploy. This can be used to track what configuration for provisioning was used for a deploy for posterity sake as well as for investigative purposes if problems were to be found. The tag name should be `release-yyyy-mm-dd` similar to that of the release PR title.

## 3) Deploy the application to production

After merging the release branch into production and tagging the cradle master branch, we can run ansible against our production server to do the deploy. Consult the cradle documentation for how to provision a production server: https://github.com/Moody-Tunes/cradle/wiki/Spinning-Up-Production-Servers#provisioning.