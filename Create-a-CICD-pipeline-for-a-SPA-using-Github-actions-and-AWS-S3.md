-----
# In progress
-----

## Before we start

This tutorial is for anyone who already has a SPA project and wants to deploy it to their S3 repository using Github Actions. 

## Prerequisite

For this tutorial, you already need to have set up your AWS environment with a CloudFront distribution and an S3 bucket. If you need help doing so, you can check [[this tutorial|Populate an AWS environment account to prepare for a SPA deployment]]. You will also need an AWS user [[with programmatic write access to the S3 bucket|Populate an AWS environment account to prepare for a SPA deployment#Prepare CICD user for your frontend]] and refresh access to the CloudFront distribution. 

Finally, you will need to have a SPA project up and running [[this tutorial|Start an Angular project]] will help you create an Angular application from scratch. This project will need the following scripts:
- `npm run test-cicd` to test the application.
- `npm run build-dev-app` to build the `dev-app` environment.
- `npm run build-test-app` to build the `test-app` environment.
- `npm run build-app` to build the `app` environment.

This tutorial also considers you have the following structure for your SPA project. This should be the case if you have followed the previously-mentioned tutorials:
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

You should already be paying for the S3 buckets and the CloudFront distributions and if you are using a public repository, the Github pipelines are free for up to [2000 minutes per month](https://github.com/pricing). Please note you will have to use a **public** repository to use environments in Github Actions for free, or to pay for a licence. At the time I am writing this tutorial [the price for a team account](https://github.com/pricing) is $4/user/month.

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
          -----------------------------------------------
          |                      |                      |
          V                      V                      V
---------------------  ---------------------  ---------------------
| A: Build dev-app  |  | A: Build test-app |  | A: Build app      |
---------------------  ---------------------  ---------------------
          |                      |                      |          
          V                      V                      V          
---------------------  ---------------------  ---------------------
| T: Automatic      |  | T: Manual         |  | T: Manual         |
---------------------  ---------------------  ---------------------
          |                      |                      |          
          V                      V                      V          
---------------------  ---------------------  ---------------------
| A: Deploy to      |  | A: Deploy to      |  | A: Deploy to      |
|    dev-app        |  |    test-app       |  |    app            |
---------------------  ---------------------  ---------------------

A: Action
T: Trigger
```

## Create a new workflow in Github

To do this, we will follow [the tutorial](https://docs.github.com/en/actions/quickstart) provided by Github. We will first start with a very basic workflow:
```
                       ---------------------
                       | T: push on master |
                       ---------------------
                                 |
                                 V
                       ---------------------
                       | A: Checkout code  |
                       ---------------------
A: Action
T: Trigger
```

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
1. Create the first step of your workflow: checkout. Write  the following content in the `test-and-deploy.yml` file:
    ```yaml
    name: Test, build code and deploy my-domain.org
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
1. Commit your code: `git add .`, `git commit -m "Initialise workflow"`, `git pull --rebase`, `git push`.

Congratulation, your very first workflow should run on Github. Let's see how it happened:

1. Go to your Github account, in your **app._my-domain.org_ project**.
1. Open the **Actions** tab.
1. You should see the workflow run called **Initialise workflow** (your commit message).
1. You can then open your workflow by clicking on it and see the different jobs. At the moment, we only defined the **Checkout-code** job.
1. You can open this job and see the different steps and how they ran.

## Continuous integration
### What we want to do

Now we have configured a basic workflow, let's add value to our project by running all the unit tests and building the application for the 3 environments `dev-app`, `test-app` and `app`.

To make it more user-friendly on the Github interface, we are going to create multiple jobs to see how the pipeline evolves. Please note each job runs in a brand new context. This is the reason why we will have to re-install Nodejs for each job needing it for example and use artefacts to share data between steps.

We are going to start building the following flow. Please note the entire pipeline will be displayed at the end of this tutorial.

```
                =====================================
                # CI pipeline for app.my-domain.org #
                =====================================
			   
                       ---------------------
                       | T: push on master |
                       ---------------------
                                 |
                                 V
                       ---------------------
                       | A: Unit tests     |
                       ---------------------
                                 |
          -----------------------------------------------
          |                      |                      |
          V                      V                      V
---------------------  ---------------------  ---------------------
| A: Build dev-app  |  | A: Build test-app |  | A: Build app      |
---------------------  ---------------------  ---------------------
```

Please note the indentation of the yaml code will be very important in the shared code. Make sure you respect it.

### Step 1: Make sure `test-and-deploy.yml` is initialised

The workflows will be triggered on `git push` events. In this version, every `git push`, regardless of the branch, will trigger the workflow. Github offer the ability [to filter on specific branches](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#using-filters) but this will not be implemented as part of this tutorial.

```yaml
name: Test, build code and deploy my-domain.org
on: [push]
jobs:
```
### Step 2: Checkout code

This job is the very beginning of the workflow. It will check out the code and create an artefact from it. The following steps will be able to access the code from this artefact. Please make sure the path to access the artefact is updated with the name of [The root of your SPA project](#create-a-new-workflow-in-github) (check the project structure if need be).

```yaml
  # Checkout:
  # The purpose of this job is to download the code and create an artefact 
  # that can be reused by the next steps.
  Checkout:
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v3
      - name: Create an artefact from the code
        uses: actions/upload-artifact@v3
        with:
          name: application_code
          path: my-domain/* # Please update this based on the root of your SPA project
```

### Step 3: Test

The purpose of this job is to unit test the code that has been placed into the artefact to make sure we can safely build the application using it. It will need to install Node.js, download the artefact built on checkout, and test the code. Please note this job depends on the "Checkout" job to be successful.

```yaml
  # A: Unit tests
  # This job run the unit tests on the application.
  Test:
    runs-on: ubuntu-latest
    needs: Checkout # Only test the code if the checkout passed
    steps:
      - name: Download code
        uses: actions/download-artifact@v3
        with:
          name: application_code
      - name: Install Node.js
        uses: actions/setup-node@v3
      - run: npm install
      - run: echo "Run tests"
      - run: npm run test-cicd
```

### Step 4: Build

Once the tests are successful, this job will build the application to be deployed in your different environments. Please note we need to reinstall Node.js here. Once this job is successful, it will create an artefact for each of the 3 environments containing the relevant build.

This job will run 3 times. Once for each environment. 

```yaml
  # A: Build all the environments
  # Once the tests are successful, this job builds the 
  # application for all the environment
  Build:
    strategy: # Run this job once for each of the env_to_build
      matrix:
        env_to_build: [ dev-app, test-app, app ]
    runs-on: ubuntu-latest
    needs: Test # Only run this step if the unit tests pass
    steps:
      - name: Download code
        uses: actions/download-artifact@v3
        with:
          name: application_code
      - name: Install Node.js
        uses: actions/setup-node@v3
      - run: npm install
      - run: npm run build-${{ matrix.env_to_build }}
      - name: Artifact build
        uses: actions/upload-artifact@v3
        with:
          name: build-${{ matrix.env_to_build }}
          path: dist/${{ matrix.env_to_build }}
```

### What we have achieved so far

The continuous integration is now complete. The pipeline Now checks out the code, tests it and builds the different archives for each of the environments. When checking the behaviour of the workflow on Github (In the repo > **Actions** tab > Click on the last commit > In the "matrix Build", click on "3 jobs complete"), the following workflow should be displayed:

![image](https://user-images.githubusercontent.com/22445374/190896737-68469a4f-477b-46d6-8c0a-0e5dbe3479c0.png)

The next step will be to deploy the archives to the relevant environments.

______
HERE

_________

## Continuous deployment
### What we want to do

Now The archives are built for each of the deployment environments, the next step is to deploy them to the relevant S3 bucket. 





Now we have configured a basic workflow, let's add value to our project by building and deploying our code to our S3 bucket. To start with, we are going to build the following workflow:
```
                       ---------------------
                       | T: push on master |
                       ---------------------
                                 |
                                 V
                       ---------------------
                       | A: Checkout code  |
                       ---------------------
                                 |
                                 V
                       ---------------------
                       | A: Unit tests     |
                       ---------------------
                                 |
                                 V 
                       ---------------------
                       | A: Build dev-app  |
                       --------------------- 
                                 |           
                                 V              
                       --------------------- 
                       | A: Deploy to      |
                       |    dev-app        |
                       ---------------------   

A: Action
T: Trigger
```

### Extract relevant AWS values

To do so, we will need the following information about our AWS environment:
- The access key ID of our CICD user, having write-access to our S3 bucket.
- The secret access key of our CICD user, having write-access to our S3 bucket.
- The S3 bucket ARN you need to deploy your code in.
- The ID of the CloudFront distribution exposing your SPA.

Note these steps will be required for the 3 accounts `my-domain-dev-app`, `my-domain-test-app` and `my-domain-app`.

#### Extract the S3 bucket ARN

First of all, the S3 bucket name:
1. In AWS, **in your my-domain-dev-app** account, go to [**S3**](https://s3.console.aws.amazon.com/s3).
1. Copy the name of the relevant S3 bucket - let's say your value is **static.dev-app._my-domain.org_**.

#### Extract CloudFront distribution ID

Now, the CloudFront distribution ID:
1. In AWS, **in your my-domain-dev-app** account, go to [**CloudFront**](https://console.aws.amazon.com/cloudfront).
1. In your list of **CloudFront Distributions**, find the relevant distribution and copy the 14-letter ID - let's say your value is **CLOUDFRONTID12**.

#### Extract CICD user credentials

Finally, the user credentials:
1. In AWS, **in your my-domain-dev-app** account, go to [**IAM**](https://console.aws.amazon.com/iam).
1. Open the **Users** section from the main menu.
1. Open your **cicd_frontend user** (or any user having (1) programmatic access (2) write access to the S3 bucket (3) CreateInvalidation access to the CloudFront distribution). We created this user in [[this tutorial|Populate an AWS environment account to prepare for a SPA deployment#Prepare CICD user for your frontend]].
1. Open the **Security credentials** tab and scroll down to the **Access keys** section.
1. Create an access key by clicking the **[Create access key]** button.
    1. Note the warning message _Never post your secret access key on public platforms, such as GitHub. This can compromise your account security._. Do not worry about this. We will not post our security credentials on Github. We will store them in our secret values.
    1. Copy the 20-letter **Access key ID** - let's say your value is **YOURACCESSKEY1111111**.
    1. Show and copy your 40-character **Secret access key** - let say your value is **YourSecretAccessKey+123456789012345678/K**.
1. You can now close your new access key. **Be aware you will not be able to see your secret-access-key value ever again**.

You are now ready to go back to Github and create your development environment.

### Create your development environment in Github

**Please be aware that creating a new environment in Github is only available for paid plans or public Github repositories.** You can also store your secret values without using the environment concept.

The following steps will have to be done for the three environments `dev-app`, `test-app` and `app`:

1. Go to your **app._my-domain.org_** project in Github.
1. In the **Settings** tab, open the **Environments** section.
1. Click the **[New environment]** button.
1. To follow our naming convention, **[Configure environment]** named **dev-app**.
1. You can now set up some **Environment protection rules**:
    - `dev-app`: I will **not** add any reviewer. This will be the "Automatic" trigger to deploy on the environment.
    - `test-app`: I will add my Github user as a reviewer. This will be the "Manual" trigger to deploy on the environment.
    - `app`:      I will add my Github user as a reviewer. This will be the "Manual" trigger to deploy on the environment.
1. In your **dev-app** environment details, scroll down to the **Environment secrets** section and add the following secrets:
    - **AWS_ACCESS_KEY_ID**: **YOURACCESSKEY1111111**.
    - **AWS_SECRET_ACCESS_KEY**: **YourSecretAccessKey+123456789012345678/K**.
    - **AWS_S3_BUCKET**: **static.dev-app._my-domain.org_**.
    - **AWS_CLOUDFRONT_DISTRIBUTION_ID**: **CLOUDFRONTID12**.

### Update Your Github workflow

To make it more user-friendly on the Github interface, we are going to create multiple jobs to see how the pipeline evolves. Please note each job runs in a brand new context. This is the reason why we will have to re-install Nodejs for each job needing it for example. 

Please note the entire pipeline will be displayed at the end of this tutorial.

#### Checkout

This job is the very beginning of the workflow. It will check out the code and create an artefact from it. The following steps will be able to access the code from this artefact.
```yaml
  # Checkout
  Checkout:
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v2
      - name: Create an artefact from the code
        uses: actions/upload-artifact@v2
        with:
          name: application_code
          path: my-domain/*
```

#### Test

The purpose of this job is to test the code that has been placed into the artefact to make sure we can safely build the application using it. It will need to install Node.js, download the artefact, and test the code. Please note this job depends on the "Checkout" job to be successful.

```yaml
  # A: Unit tests
  Test:
    runs-on: ubuntu-latest
    needs: Checkout
    steps:
      - name: Download code
        uses: actions/download-artifact@v2
        with:
          name: application_code
      - name: Install Node.js
        uses: actions/setup-node@v2.2.0
      - run: npm install
      - run: echo "Run tests"
      - run: npm run test-cicd
```

#### Build

Once the tests are successful, this job will build the application to be deployed in your different environments. Please note we need to reinstall Node.js here. Indeed, as mentioned earlier, this job will be executed in a brand new context, so Node.js is not yet installed here. Once this job is successful, it will create an artefact containing the build.

```yaml  # A: Build all the environments
  # Once the tests are successful, this job builds the 
  ## application for all the environment
  Build:
    strategy:
      matrix:
        environment: [ dev-app, test-app, app ]
    runs-on: ubuntu-latest
    needs: Test
    steps:
      - name: Download code
        uses: actions/download-artifact@v2
        with:
          name: application_code
      - name: Install Node.js
        uses: actions/setup-node@v2.2.0
      - run: npm install
      - run: npm run build-${{ matrix.environment }}
      - name: Artifact build
        uses: actions/upload-artifact@v2
        with:
          name: build-${{ matrix.environment }}
          path: dist/${{ matrix.environment }}
```

#### Deploy to dev-app

```yaml
  # A: Deploy to dev-app
  # Once the build is successful, this job downloads 
  # the created artefact and deploys it to AWS. Once 
  # the deployment is done, it will aso invalidate the 
  # CloudFront distribution to make sure changes are
  # propagated 
  Deploy:
    runs-on: ubuntu-latest  
    needs: Build
    environment: dev-app
    steps:
      - name: Download code
        uses: actions/download-artifact@v2
        with:
          name: build-dev-app
          path: build-directory
      - name: Setup AWS SAM CLI
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets. AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets. AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-1
      - run: echo "Deploy to S3."
      - run: aws s3 sync --delete --exact-timestamps build-directory s3://${{ secrets.AWS_S3_BUCKET }}
      - run: echo "Invalidate CloudFront distribution."
      - run: aws cloudfront create-invalidation --distribution-id ${{ secrets.AWS_CLOUDFRONT_DISTRIBUTION_ID }} --paths "/*"
      - run: echo "Deployment status - ${{ job.status }}."
```

#### Review and deploy the code

Now all your jobs can be put together:

```yaml
name: Test, build code and deploy to dev-app
# T: push on master
on: [push]
jobs:
  # Checkout:
  # The purpose of this job is to download the code and create an artefact 
  # that can be reused by the next steps.
  Checkout:
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v2
      - name: Create an artefact from the code
        uses: actions/upload-artifact@v2
        with:
          name: application_code
          path: my-domain/*

  # A: Unit tests
  # This job runs the unit tests on the application.
  Test:
    runs-on: ubuntu-latest
    needs: Checkout
    steps:
      - name: Download code
        uses: actions/download-artifact@v2
        with:
          name: application_code
      - name: Install Node.js
        uses: actions/setup-node@v2.2.0
      - run: npm install
      - run: echo "Run tests"
      - run: npm run test-cicd

  # A: Build dev-app
  # Once the tests are successful, this job builds the 
  # application for the dev-app environment
  Build:
    runs-on: ubuntu-latest
    needs: Test
    steps:
      - name: Download code
        uses: actions/download-artifact@v2
        with:
          name: application_code
      - name: Install Node.js
        uses: actions/setup-node@v2.2.0
      - run: npm install
      - run: npm run build-dev-app
      - name: Artifact build
        uses: actions/upload-artifact@v2
        with:
          name: build-dev-app
          path: dist/dev-app

  # A: Deploy to dev-app
  # Once the build is successful, this job downloads 
  # the created artefact and deploys it to AWS. Once 
  # the deployment is done, it will aso invalidate the 
  # CloudFront distribution to make sure changes are
  # propagated 
  Deploy:
    runs-on: ubuntu-latest  
    needs: Build
    environment: dev-app
    steps:
      - name: Download code
        uses: actions/download-artifact@v2
        with:
          name: build-dev-app
          path: build-directory
      - run: ls
      - name: Setup AWS SAM CLI
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets. AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets. AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-1
      - run: echo "Deploy to S3."
      - run: aws s3 sync --delete --exact-timestamps build-directory s3://${{ secrets.AWS_S3_BUCKET }}
      - run: echo "Invalidate CloudFront distribution."
      - run: aws cloudfront create-invalidation --distribution-id ${{ secrets.AWS_CLOUDFRONT_DISTRIBUTION_ID }} --paths "/*"
      - run: echo "Deployment status - ${{ job.status }}."
```

Your code can now be pushed: `git add .`, `git commit -m "Deploy to S3 on dev-app only"`, `git push`.

You can now go back to the Github **Actions** tab, and select the **Deploy to S3 on dev-app only** workflow. You will see a very nice workflow:

| Checkout | -> | Test | -> | Build | -> | Deploy |

## Deploy your code across multiple environments
-----
In progress
-----

-----
## What is next?

/// You are now here ///. /// Next step is to go there ///.