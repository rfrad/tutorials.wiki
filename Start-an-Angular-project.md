## Before we start

This tutorial is for anyone who wants to start a basic Angular project from scratch. It will also show how to create different environments in your Angular configuration.

We will make sure that at the end of this tutorial everything is set up for you to test and build your application.

## Prerequisite

For this tutorial, make sure both [Node.js](https://nodejs.org/) and [npm](https://docs.npmjs.com/getting-started/what-is-npm) are installed on your local machine. `npm` should have been installed with Node.js. You will also need [git](https://git-scm.com/), which can be installed using Atlassian's [tutorial](https://www.atlassian.com/git/tutorials/install-git) if you need.

You will also need a repository hosting service to store your code. If you do not already have one, I would recommend you use Github or Bitbucket. They both offer a free product that will allow you to get started. The advantage of using such platforms is also their CICD capabilities. I will use Github as it actually offers [2000 minutes of free build/month](https://github.com/pricing) when Bitbucket only offers [50 minutes of free build/month](https://www.atlassian.com/software/bitbucket/pricing). Also, Github offers the 2FA for free. The strength of Bitbucket is how well it integrates with the other Atlassian products (Confluence, Jira). If you use the Atlassian suite, you might want to consider Bitbucket.

In the next tutorials, we will create a CICD pipeline using Github.

We are going to manipulate a few files as well. You might want to have your IDE up and running for this. I will personally use [Visual Studio Code](https://code.visualstudio.com/download). 

If you only create your Github account or Bitbucket account now, you will also need to create an access token to access your repositories.
- [Github](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token): **<your_user>** > **Settings** > **Developer settings** > **Personal access token** > **[Generate a personal access token](https://github.com/settings/tokens/new)** - Give access to **repo** and **workflow**.
- [Bitbucket](https://support.atlassian.com/bitbucket-cloud/docs/app-passwords/): Click on **<your_user>** > **Labs** > **App passwords** > **[Create app password]** > Give access to **Project**, **Repositories** and **Pipelines**.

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
1. Log in to your provider dashboard and **go to your repositories**.
1. **Create a new repository**. I will call mine **app._my-domain.org_** (this is the URL I will expose my application on production). I recommend you create a README and a `.gitignore` file for your Node.js application.
1. Once your repository is created, **copy the clone directive** for the repository (it should be there in Bitbucket, it is under the **[Code]** button for Github). The URL should be suffixed by `.git`.
1. Go to your local machine, open a **command prompt**/**console** and go to your project directory.
1. **Clone your repository**: `git clone https://<YOUR_REPOSITORY>.git`.
1. A new window has opened. **Log in** using your provider **access token** or **app password** there.
1. Once the clone is complete, the `app.my-domain.org` directory has just been downloaded from git. Go to the directory: `cd app.my-domain.org`.

You are now ready to start your angular project.

## Start Angular project
### Create an empty project

We are going to follow [the tutorial provided by Angular](https://angular.io/guide/setup-local) to set up the project:
1. Open your **command prompt**/**console** (if not done yet or if you have closed it).
1. Make sure Angular is globally installed: `npm install -g @angular/cli`.
1. You can make sure the install is successful by checking the installed version: `ng version`.
1. Make sure you are <ins>in the git repository you created during the previous step for the application</ins>: Go to the directory: `cd <YOUR_ROOT>/app.my-domain.org`.
1. **Create a new project**: `ng new my-domain`.
    - Would you like to add Angular routing? **Y** - this will help you having granularity to protect your application pages.
    - Which stylesheet format would you like to use? **SCSS** - this is up to you. I like SCSS.
1. Now the project is created, let's run your tests (and keep them running while you develop): **Open a separate command prompt and run the following commands**: `cd <YOUR_ROOT>/app.my-domain.org/my-domain`, `ng test`. A browser should open itself. These are your tests. Just make sure all of them are passing before committing any code.
1. Now we know how to test our code, let's update its content:
    - Define what you want to see in the test file: Open file `my-domain/src/app/app.component.spec.ts` and update the third test:
        ```typescript
        it('should render title', () => {
            const fixture = TestBed.createComponent(AppComponent);
            fixture.detectChanges();
            const compiled = fixture.nativeElement;
            expect(compiled.querySelector('.content span').textContent).toContain('Welcome to my-domain SPA!');
        });
        ```
    - Now we updated the tests, and not the application yet, the test `AppComponent should render title` should fail. Let's fix it:
        - Open file `my-domain/src/app/app.component.html`. As defined in the test, we need:
            - An element with the class `.content`.
            - Containing a `span` element.
            - Containing the text `Welcome to my-domain SPA!`.
        - Replace the file content with:
            ```html
            <div class="content">
                <span>Welcome to my-domain SPA!</span>
            </div>
            <!-- This is the Angular routing we activated during the creation: -->
            <router-outlet></router-outlet>
            ```
1. Now let's make sure it is all working: 
    - All your tests should be green.
    - In another (third) command prompt, **start your website server**: `cd <YOUR_ROOT>/app.my-domain.org/my-domain`, `ng serve`. 
    - In a browser, **open** `http://localhost:4200`: Congratulations! You can see the default page of your application: **Welcome to my-domain SPA!**.
1. After going back to your main command prompt, just commit your changes: `git add .`, then `git commit -m "Create Angular app"`.

### Create environments
#### Get ready

To define our different environments, we are going to follow [the tutorial](https://itnext.io/multi-environment-setup-for-your-angular-app-a211d72f1ff1) offered by [Giancarlo Buomprisco](https://medium.com/@.gc?source=post_page-----a211d72f1ff1--------------------------------).

In [[one of the previous tutorials|Populate an AWS environment account to prepare for a SPA deployment]], we decided to name our different environments as follow:

| environment    | front-end                | back-end                 | environment alias |
|----------------|--------------------------|--------------------------|------------------:|
| production     | app._my-domain.org_      | api._my-domain.org_      | app               |
| test           | test-app._my-domain.org_ | test-api._my-domain.org_ | test-app          |
| dev            | dev-app._my-domain.org_  | dev-api._my-domain.org_  | dev-app           |

We are going to follow the same naming convention for our frontend app.

In order to do this, you might want to use your IDE. If you use Visual Studio Code, just open the IDE on the `my-domain` folder:
1. Go to your git folder: `cd <YOUR_ROOT>/app.my-domain.org`.
1. Open VS Code: `code my-domain`.

#### What are the environments

Angular offers the concept of environments, which allows us to use different configurations depending on where the code is deployed. The idea is to use the file `my-domain/src/environments/environment.ts` across the application. The `environment` object stored in this file will be overwritten at build time by the relevant configuration (stored in `my-domain/src/environments/environment.<relevant-env>.ts`) to match the environment we are running in. Everything happens in the frontend, so of course, <ins>**do not store secrets in these files**</ins>.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         When we created our application, Angular auto-created a production environment. The idea of this tutorial is to create similar environments.

Here, we are going to create 3 new environments at the same time:
- `app`
- `test-app`
- `dev-app`

#### Set up the environments

Let's get started:
1. Update your main environment file:
    - `my-domain/src/environments/environment.ts`:
        ```typescript
        export const environment = {
          production: false,
          envName: 'localhost',
          apiServer: 'dev-api.my-domain.org' // Our localhost application will use our dev backend
        };
        ```
1. Create your environment files:
    - `my-domain/src/environments/environment.dev-app.ts`:
        ```typescript
        export const environment = {
          production: true,
          envName: 'dev-app',
          apiServer: 'dev-api.my-domain.org'
        };
        ```
    - `my-domain/src/environments/environment.test-app.ts`:
        ```typescript
        export const environment = {
          production: true,
          envName: 'test-app',
          apiServer: 'test-api.my-domain.org'
        };
        ```
    - `my-domain/src/environments/environment.app.ts`:
        ```typescript
        export const environment = {
          production: true,
          envName: 'app',
          apiServer: 'api.my-domain.org'
        };
        ```
1. Let Angular know about the new environments (we need to keep the development environment as it is the one used for localhost):
    - Open file `my-domain/angular.json`
        ```typescript
        // angular.json
        // look for object $.projects.my-domain.architect.build.configurations:
        "configurations": {
            "dev-app": {
              "fileReplacements": [{
                "replace": "src/environments/environment.ts",
                "with": "src/environments/environment.dev-app.ts"
              }]
            },
            "test-app": {
              "fileReplacements": [{
                "replace": "src/environments/environment.ts",
                "with": "src/environments/environment.test-app.ts"
              }]
            },
            "app": {
              "fileReplacements": [{
                "replace": "src/environments/environment.ts",
                "with": "src/environments/environment.app.ts"
              }]
            },
            "development": {
              "buildOptimizer": false,
              "optimization": false,
              "vendorChunk": true,
              "extractLicenses": false,
              "sourceMap": true,
              "namedChunks": true
            }
        },
        "defaultConfiguration": "development"
        ```
1. Let Angular know how to serve the environment-based application (don't forget to update the _my-domain_ values!):
    - Open file `my-domain/angular.json`
        ```typescript
        // angular.json
        // look for object $.projects.my-domain.architect.serve:
        "serve": {
          "builder": "@angular-devkit/build-angular:dev-server",
          "configurations": {
            "dev-app": {
              "browserTarget": "my-domain:build:dev-app"
            },
            "test-app": {
              "browserTarget": "my-domain:build:test-app"
            },
            "app": {
              "browserTarget": "my-domain:build:app"
            },
            "development": {
              "browserTarget": "my-domain:build:development"
            }
          },
          "defaultConfiguration": "development"
        },
        ```
1. While you are here, and since we do not need it anymore, feel free to remove the `my-domain/src/environments/environment.prod.ts` file.
1. Let's see how all this work:
    1. Define what you want to achieve. In file `my-domain/src/app/app.component.spec.ts`, update the third test to be environment-specific:
        ```typescript
        import { environment } from 'src/environments/environment';
        ...
        it('should render title', () => {
            const fixture = TestBed.createComponent(AppComponent);
            fixture.detectChanges();
            const compiled = fixture.nativeElement;
            expect(compiled.querySelector('.content span').textContent).toContain('Welcome to the environment ' + environment.envName + ' of my-domain SPA!');
        });
        ```
    1. Once again the test `AppComponent should render title` should fail. Let's fix it: 
    1. In file `my-domain/src/app/app.component.ts`, add the field `env`:
        ```typescript
        import { environment } from 'src/environments/environment';
        ...
        export class AppComponent {
            // ...
            env = environment.envName;
        }
        ```
    1. In file `my-domain/src/app/app.component.html`, replace the content of `<div class="content"><span>` with:
        - `Welcome to the environment {{ env }} of my-domain SPA!`.
    1. Now if you start your server:
        - with `ng serve`, you should see **Welcome to the environment localhost of my-domain SPA!**
        - with `ng serve -c=dev-app`, you should see **Welcome to the environment dev-app of my-domain SPA!**
        - with `ng serve -c=test-app`, you should see **Welcome to the environment test-app of my-domain SPA!**
        - with `ng serve -c=app`, you should see **Welcome to the environment app of my-domain SPA!**

#### Define build scripts for the environments

Now we know our environments have been configured properly, we can create the build scripts for each of them:
1. Add build script for each of our environments. This will let our CICD pipeline know how to build our different environments: update file `my-domain/package.json`, look for object `$.scripts` and add the following values:
    ```typescript
   "scripts": {
       ..., // Keep existing scripts
       "build-dev-app": "ng build -c=dev-app --output-path dist/dev-app --aot=true",
       "build-test-app": "ng build -c=test-app --output-path dist/test-app --aot=true",
       "build-app": "ng build -c=app --output-path dist/app --aot=true"
    },
    ```
1. All done now. Your environments can be built by running `npm run build-dev-app`, `npm run build-test-app` and `npm run build-app`.
1. Do not forget to commit your changes: `git add .`, `git commit -m "Create environments"`, `git pull --rebase`, `git push`.

### Add useful scripts

As you can see, in order to test the application, we just need to run `ng test`. It creates a server that automatically reloads and keeps on testing the codes as we develop it. This is awesome. But our CICD tool will not need this. It will only need to run the tests once to define whether it is valid or not. Furthermore, it will need to not open a Chrome browser when running all the tests. 

Let's create the script that will allow doing so: 

1. The tests of an Angular project are run using Karma. The first step is to configure karma to be able to be launched as "Chrome headless": Update the file `my-domain/karma.conf.js` so it knows how to start the tests without launching Chrome:
    ```typescript
    module.exports = function (config) {
      config.set({
        ..., // Keep other fields
        customLaunchers: {
          ChromeHeadlessCicd: {
            base: 'ChromeHeadless',
            flags: ['--no-sandbox', '--disable-gpu']
          }
        }
      });
    };
    ```

1. Update the file `my-domain/package.json`, look for object `$.scripts` and add the following values:
    ```typescript
   "scripts": {
       ..., // Keep existing scripts
       "test-cicd": "ng test --no-watch --sourceMap=false --code-coverage=true --browsers=ChromeHeadlessCicd"
    },
    ```
1. Done! You can now run the script `npm run test-cicd` to run your tests only once and they will give you some information about your test coverage.
1. Do not forget to commit your changes: `git add .`, `git commit -m "Add test script for CICD"`, `git pull --rebase`, `git push`.

## What is next?

You are now ready to start developing your application. The next step will be to set up your CICD pipeline to test your code each time it is pushed to git, and to auto-deploy it on your dev-app environment. [[This tutorial|Create a CICD pipeline for a SPA using Github actions and AWS S3]] will show you how to create a CICD pipeline using [**Github Actions**](https://github.com/features/actions) and [**AWS S3**](https://aws.amazon.com/s3/).