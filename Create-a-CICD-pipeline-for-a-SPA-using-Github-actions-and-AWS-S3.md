## Before we start

This tutorial is for anyone who already has a SPA project and wants to deploy it to their S3 repository using Github Actions. 

## Prerequisite

For this tutorial, you already need to have set up your AWS environment with a CloudFront distribution and an S3 bucket. If you need help doing so, you can check [[this tutorial|Populate an AWS environment account to prepare for a SPA deployment]]. You will also need an AWS user with programmatic write access to the S3 bucket and refresh access to the CloudFront distribution. 

Finally, you will need to have a SPA project up and running [[this tutorial|Start an Angular project]] will help you create an Angular application from scratch. This project will need the following scripts:
- `npm run test-cicd` to test the application.
- `npm run build-dev-app` to build the `dev-app` environment.
- `npm run build-test-app` to build the `test-app` environment.
- `npm run build-app` to build the `app` environment.

I will consider you have followed the different mentioned tutorials before getting here. As an overview, please note the project has the following structure:
```
app.my-domain.org/       <------ This is the main directory of the git project.
  ├ .git/                <------ This contains your git configuration.
  ├ ...                  <------ A few other files such as .gitignore, README.md etc.
  └ my-domain/           <------ The root of your SPA project.
    ├ ...                <------ The SPA files.
    └ package.json       <------ The file defining the mentioned scripts.
```

## What technologies are we going to use?

We are mainly going to use [Github actions](https://github.com/features/actions) to set up the workflow. However, we will need to use AWS to retrieve credentials from the CICD AWS user and the details of our resources.

## What are the costs?

Actually, none! You should already be paying for the S3 buckets and the CloudFront distributions and the Github pipeline are free up to [2000 minutes per month](https://github.com/pricing).

-----
# Play time now!

In this tutorial, I am showing how to deploy the SPA _app.my-domain.org_. Without stating the obvious here: please replace each occurrence of "_my-domain.org_" with your own domain name!

## Get started

The very first step is to define your workflow. Here is the one we will build here:
```
               =======================================
               # CICD pipeline for app.my-domain.org #
               =======================================
			   
                       ---------------------
                       | T: push on master |
                       ---------------------
                                 |
                                 V
                       ---------------------
                       | A: Unit tests     |
                       ---------------------
                                 |
                                 V
          -----------------------------------------------
          |                      |                      |
          V                      V                      V
---------------------  ---------------------  ---------------------
| A: Build dev-app  |  | A: Build test-app |  | A: Build app      |
---------------------  ---------------------  ---------------------
          |                      |                      |          
          V                      V                      V          
---------------------  ---------------------  ---------------------
| A: Deploy to      |  | T: Manual         |  | T: Manual         |
|    dev-app        |  ---------------------  ---------------------
---------------------            |                      |          
                                 V                      V          
                       ---------------------  ---------------------
                       | A: Deploy to      |  | A: Deploy to      |
                       |    test-app       |  |    app            |
                       ---------------------  ---------------------

A: Action
T: Trigger

```

## Create a new workflow in Github

To do this, we will follow [the tutorial](https://docs.github.com/en/actions/quickstart) provided by Github. 

The very first step is to create a Github workflow for your repository:
1. Go to **<YOUR_ROOT/app.my-domain.org** and create the file `.github/workflows/test-and-deploy.yml`.
1. You should now have the following structure:
    ```
    app.my-domain.org/               <------ This is the main directory of the git project.
      ├ .github
      │    └ workflows
      │        └ test-and-deploy.yml <------ This is where you will implement your workflow
      ├ .git/
      ├ ...                          <------ A few other files such as .gitignore, README.md etc.
      └ my-domain/                   <------ The root of your SPA project.
    ```
1. Create the first step of your workflow: checkout. Write  the following content in the file `test-and-deploy.yml`:
    ```
    name: Test, build code and deploy to dev-app
    on: [push]
    jobs:
      Checkout-code:
        runs-on: ubuntu-latest
        steps:
          - run: echo "Checkout the code from ${{ github.repository }}."
          - name: Check out repository code
            uses: actions/checkout@v2
          - run: echo "Checkout status - ${{ job.status }}."
    ```
1. Commit you code: `git add .`, `git commit -m "Initialise workflow"`, `git pull --rebase`, `git push`.

## Step 3

-----
## What is next?

/// You are now here ///. /// Next step is to go there ///.