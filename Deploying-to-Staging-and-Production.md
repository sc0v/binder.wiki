Spring Carnival Committee hosts two versions of Binder:

- **Production** (https://binder.springcarnival.org) - This environment is the production environment used to manage Spring Carnival and contains real data. *Do not deploy changes to this instance without first testing in the staging instance.*

- **Staging** (https://binder-dev.springcarnival.org) - This environment is a remote version of our development environment. This environment is used to present and test changes in a publicly accessible environment before deploying them to the production instance.

## Deploying to Staging

Changes are automatically deployed to our staging environment when changes are pushed to our repo.

## Deploying to Production 

Changes are automatically deployed to our production environment when a [tagged release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) is created. Tags are automatically generated for each commit pushed to GitHub, so make sure you select the correct tag when creating a release.

## Hacky Ways to Deploy to Production

If for some reason you need to deploy changes to production without creating a release, there are multiple ways to do so:

### Call `./binderbounce.sh` directly

Changes can also be applied to production by SSH-ing into Binder's production VM and running `./binderbounce.sh`. 

Creating a release also executes this command, so this will just pull the most recent tagged release manually.

### Hotfix Changes
⚠️⚠️⚠️***HOTFIXING SHOULD ONLY BE DONE AS A LAST RESORT***⚠️⚠️⚠️

Except for urgent scenarios (i.e. Binder breaks during Build Week and needs to be fixed ASAP) you should **NEVER** directly edit Binder's code in production! If you must hotfix, be sure to thoroughly test your code beforehand and immediately push your changes to GitHub after the problem is resolved, as otherwise your changes will be overwritten by the next push to production.

1. SSH into Binder's production VM
2. Enter the production Podman instance: `podman exec -it binder bash`
3. Edit files as necessary using nano/vim/emacs
4. Exit the Podman instance: `Ctrl+d`
5. Restart the Podman instance: `podman restart binder`
6. *Push your changes to GitHub as soon as possible*

