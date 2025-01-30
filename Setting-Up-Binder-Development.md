Follow these instructions to get Binder running locally on your computer for testing and development!

This guide assumes you are familiar with creating folders in your operating system's terminal and have `git` installed (Run `git --version` from the command line to check). Instructions to install git can be found at [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

## Fork and clone the Binder repository on Github
Fork Binder using the "Fork" Button in the top right of the Github screen, and clone your forked repository
>`git clone https://github.com/link_to/your_binder binder`

## Set up dependencies for Binder development
Binder uses Docker to manage dependencies and make setting up your development environment easier! If you don't already have docker on your computer, visit [https://www.docker.com/](https://www.docker.com/) to download Docker Desktop.

Then, before the first time running Binder you need to build the Binder Docker image that includes all of the code and dependencies required to run Binder using 
>`docker compose build`.

## Run Binder Locally
### Windows:
Once the Binder Docker image has been built, start the Binder image by running 

>`docker compose up --watch`

After a few seconds, Binder should be running at [http://localhost:3000/](http://localhost:3000/)!

**Note:** If you run into an error about pending migrations your first time running Binder, run the following two commands to set up the database:
> `docker compose exec web rails db:migrate`

> `docker compose exec web rails db:fixtures:load`

**Note:** After you've closed Binder (Using Ctrl+C), be sure to run 
>`docker compose down`

to close the Docker container.

### MacOS or Linux:
Once the Binder Docker image has been built, start the Binder image by running 

>`./binder rails s`

Note that if you get a "Permission Denied" error, you may need to run `chmod +x binder` and try again.

**Note:** If you run into an error about pending migrations your first time running Binder, run the following two commands to set up the database:
> `./binder rails db:migrate`

> `./binder rails db:fixtures:load`

## Run Other Rails Commands
Occasionally, we want to run other commands related to Binder for testing (e.g. `rails console`). You can run any traditional rails command by running 

>`docker compose exec web COMMAND_NAME`.

For MacOS or Linux users, we also have a `binder` bash script to run rails commands easily. Simply run

>`./binder [command to run]`

to run the command. Note that if you get a "Permission Denied" error, you may need to run `chmod +x binder` and try again.

## VSCode Extension
VSCode doesn't support Ruby syntax highlighting natively. A Ruby LSP Extension such as [Shopify's](https://marketplace.visualstudio.com/items?itemName=Shopify.ruby-lsp) can make it easier to figure out what's going on in a Rails file.