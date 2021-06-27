## Who is this tutorial for?

For anyone who wants to start a basic Angular project from scratch. 

## Prerequisite

For this tutorial, make sure both [Node.js](https://nodejs.org/) and [npm](https://docs.npmjs.com/getting-started/what-is-npm) are installed on your local machine. `npm` should have been installed with Node.js. You will also need [git](https://git-scm.com/) to be installed. Atlassian offers [a very useful tutorial](https://www.atlassian.com/git/tutorials/install-git) to install it.

For this tutorial, you will use a git repository and your local environment. 

You will also need a repository hosting service to store your code. If you do not already have one, I would recommend you use Github or Bitbucket. They both offer a free product that will allow you to get started. The advantage of using such platforms is also their CICD capabilities. I will use Github as it actually offers [2000 minutes of free build/month](https://github.com/pricing) when Bitbucket only offers [50 minutes of free build/month](https://www.atlassian.com/software/bitbucket/pricing). Also, Github offers the 2FA for free. The strength of Bitbucket is how well it integrates with the other Atlassian products (Confluence, Jira). If you use the Atlassian suite, you might want to consider Bitbucket more.

We are going to manipulate a few files as well. You might want to have your IDE up and running for this. I will personally use [Visual Studio Code](https://code.visualstudio.com/download). 

In the next tutorials, we will create a CICD pipeline using Github.

If you only create your Github account or Bitbucket account now, you will also need to create an access token to access your repositories.
- [Github](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token): **<your_user>** > **Settings** > **Developer settings** > **Personal access token** > **[Generate a personal access token](https://github.com/settings/tokens/new)** - Give access to **repo** and **workflow**.
- [Bitbucket](https://support.atlassian.com/bitbucket-cloud/docs/app-passwords/): Clickon **<your_user>** > **Labs** > **App passwords** > **[Create app password]** > Give access to **Project**, **Repositories** and **Pipelines**.

## What technologies are we going to use?

We are going to use git to clone a repository on your local machine, then Angular CLI to develop the basic application. 

## What are the costs?

- Creating and committing code to your repository hosting service is most likely going to be free.
- Creating an Angular application is completely free.

-----
# Play time now!

In this tutorial, I am showing how to create an application for the SPA hosted on _my-domain.org_. Without stating the obvious here: please replace each occurrence of "_my-domain.org_" with your own domain name!

## Create a repository in your repository hosting service

Whatever provider you use:
1. Log in to your provider dashboard and go to your repositories.
1. Create a new repository. I will call mine **app._my-domain.org_** (this is the URL I will expose my application on production). I recommend you create a README and a `.gitignore` file for your Node.js application.
1. Once your repository is created, copy the clone directive for the repository (it should be there in Bitbucket, it is under the **[Code]** button for Github). The URL should be suffixed by `.git`.
1. Go to your local machine, open a **command prompt**/**console** and go to your project directory.
1. Clone your repository: `git clone https://<YOUR_REPOSITORY>.git`.
1. A new window has opened. Use your provider **access token** or **app password** there.
1. Once the clone is complete, an `app.my-domain.org` directory has just been created. Go to the directory: `cd app.my-domain.org`.

You are now ready to start your angular project.

## Start Angular project
### Create an empty project

We are going to follow [the tutorial provided by Angular](https://angular.io/guide/setup-local) to set up the project:
1. Open your **command prompt**/**console** (if not done yet or if you have closed it).
1. Make sure Angular is globally installed: `npm install -g @angular/cli`.
1. You can make sure the install is successful by checking the installed version: `ng version`.
1. Make sure you are <ins>in the git repository you created during the previous step for the application</ins>: Go to the directory: `cd <YOUR_ROOT>/app.my-domain.org`.
1. Create a new project: `ng new my-domain`.
    - Would you like to add Angular routing? **Y** - this will help you having granularity to protect your application pages.
    - Which stylesheet format would you like to use? SCSS - this is up to you. I like SCSS.
1. Now the project is created, let's update its content:
    - Open file `my-domain/src/app/app.component.html` and replace its content by:
        ```
        Welcome to my-domain SPA!
        <!-- This is the Angular routing we activated during the creation: -->
        <router-outlet></router-outlet>
        ```
1. Now let's make sure it is all working: `cd my-domain`, `ng serve`. (After testing the connection, you will need a Ctrl + C to go back to your command prompt).
1. In a browser, open `http://localhost:4200`: Congratulations! You can see the default page of your application: **Welcome to my-domain SPA!**.
1. After a Ctrl + C in your command prompt, just commit your changes: `git add .`, then `git commit -m "Create Angular app"`.

### Create environments

In order to do this, you might want to use your IDE. If you use Visual Studio Code, just open the IDE on the `my-domain` folder:
1. Go to your git folder: `cd <YOUR_ROOT>/app.my-domain.org`.
1. Open VS Code: `code my-domain`.

TO BE CONTINUED

## Step 3

-----
## What is next?

/// You are now here ///. /// Next step is to go there ///.