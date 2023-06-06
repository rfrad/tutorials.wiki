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

You should already be paying for the S3 buckets and the CloudFront distributions and if you are using a public repository, the GitHub pipelines are free for up to [2000 minutes per month](https://github.com/pricing). Please note you will have to use a **public** repository to use environments in Github Actions for free, or to pay for a license. At the time I am writing this tutorial [the price for a team account](https://github.com/pricing) is $4/user/month.

-----
# Play time now!

In this tutorial, I am showing how to deploy the SPA _app.my-domain.org_. Without stating the obvious here: please replace each occurrence of "_my-domain.org_" with your own domain name!

## Get started

The very first step is to define the workflow. Here is the one we will build in this tutorial:
```
               =======================================
               # CICD pipeline for app.my-domain.org #
               =======================================
			   
                       ---------------------
                       | T: Git push       |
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

## Create a new workflow in GitHub

To do this, we will follow [the tutorial](https://docs.github.com/en/actions/quickstart) provided by GitHub. We will first start with a very basic workflow:
```
                       ---------------------
                       | T: Git push       |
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
      ├ ...                          <------ A few other files such as .gitignore, README.md, etc.
      └ my-domain/                   <------ The root of your SPA project.
    ```
1. Create the first step of your workflow: checkout. Write  the following content in the `test-and-deploy.yml` file:
    ```yaml
    name: Very first workflow
    on: [push]
    jobs:
      Checkout:
        runs-on: ubuntu-latest
        steps:
          - run: echo "Checkout the code from ${{ github.repository }}."
          - name: Check out repository code
            uses: actions/checkout@v2
          - run: echo "Checkout status - ${{ job.status }}."
    ```
1. Commit your code: `git add .`, `git commit -m "Initialise workflow"`, `git pull --rebase`, `git push`.

Congratulation, your very first workflow should run on GitHub. Let's see how it happened:

1. Go to your Github account, in your **app._my-domain.org_ project**.
1. Open the **Actions** tab.
1. You should see the workflow run called **Initialise workflow** (your commit message).
1. You can then open your workflow by clicking on it and see the different jobs. For now, we have only defined the **Checkout-code** job.
1. You can open this job and see the different steps and how they ran.

## Continuous integration
### What we want to do

Now we have configured a basic workflow, let's add value to our project by running all the unit tests and building the application for the 3 environments `dev-app`, `test-app` and `app`.

To make it more user-friendly on the GitHub interface, we are going to create multiple jobs to see how the pipeline evolves. Please note each job runs in a brand new context. This is the reason why we will have to re-install Nodejs for each job needing it for example and use artifacts to share data between steps.

We are going to start building the following flow. Please note the entire pipeline will be displayed at the end of this tutorial.

```
                =====================================
                # CI pipeline for app.my-domain.org #
                =====================================
			   
                       ---------------------
                       | T: Git push       |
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

A: Action
T: Trigger
```

Please note the indentation of the yaml code will be very important in the shared code. Make sure you respect it.

### Step 1: Make sure `test-and-deploy.yml` is initialised

The workflows will be triggered on `git push` events. In this version, every `git push`, regardless of the branch, will trigger the workflow. GitHub offers the ability [to filter on specific branches](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#using-filters) but this will not be implemented as part of this tutorial.

```yaml
name: Test, build code and deploy my-domain.org
on: [push]
jobs:
```
### Step 2: Checkout code

This job is the very beginning of the workflow. It will check out the code and create an artifact from it. The following steps will be able to access the code from this artifact. Please make sure the path to access the artifact is updated with the name of [The root of your SPA project](#create-a-new-workflow-in-github) (check the project structure if need be).

```yaml
  # Checkout:
  # The purpose of this job is to download the code and create an artifact 
  # that can be reused by the next steps.
  Checkout:
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v3
      - name: Create an artifact from the code
        uses: actions/upload-artifact@v3
        with:
          name: application_code
          path: my-domain/* # TODO: Please update this based on the root of your SPA project
```

### Step 3: Test

The purpose of this job is to unit test the code that has been placed into the artifact to make sure we can safely build the application using it. It will need to install Node.js, download the artifact built on checkout, and test the code. Please note this job requires the "Checkout" job to have been successful to start.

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
      - run: npm run test-cicd
```

### Step 4: Build

Once the tests are successful, this job will build the application to be deployed in your different environments. Please note we need to reinstall Node.js here. Once this job is successful, it will create an artifact for each of the 3 environments containing the relevant build.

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

The continuous integration is now complete. The pipeline Now checks out the code, tests it and builds the different archives for each of the environments. When checking the behavior of the workflow on Github (In the repo > **Actions** tab > Click on the last commit > In the "matrix Build", click on "3 jobs complete"), the following workflow should be displayed:

![image](https://user-images.githubusercontent.com/22445374/190896737-68469a4f-477b-46d6-8c0a-0e5dbe3479c0.png)

The next step will be to deploy the archives to the relevant environments.

## Continuous deployment
### What we want to do

Now The archives are built for each of the deployment environments, the next step is to deploy them to the relevant S3 bucket. 

The idea is to implement the end of the pipeline:

```
                =====================================
                # CD pipeline for app.my-domain.org #
                =====================================
			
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

The build steps have already been set up [earlier in this tutorial](#step-4-Build). This new section is about building the Deploy steps. 

To do so, we will use Github environments. These offer the ability to store secret values related to specific resources. This tutorial is going to use them to store AWS credentials or AWS resources required for the deployment.

The triggers mentioned in the above diagram are part of the environment setup. They will not appear in the YAML file but will be configured using tick-boxes in the GitHub environments. 

### Step 5: Extract relevant AWS values

To do so, you will need the following information about your AWS environments:
- The access key ID of our CICD user, with write access to the S3 bucket.
- The secret access key of our CICD user, with write access to the S3 bucket.
- The S3 bucket ARN where the SPA will be hosted.
- The ID of the CloudFront distribution exposing the SPA.

Note these steps will be required for the 3 accounts `my-domain-dev-app`, `my-domain-test-app` and `my-domain-app`.

#### Extract the S3 bucket ARN

First of all, the S3 bucket name:
1. In AWS, **in your my-domain-dev-app** account, go to [**S3**](https://s3.console.aws.amazon.com/s3).
1. Copy the name of the relevant S3 bucket - let's say your value is **static.dev-app._my-domain.org_**.

#### Extract CloudFront distribution ID

Now, the CloudFront distribution ID:
1. In AWS, **in your my-domain-dev-app** account, go to [**CloudFront**](https://console.aws.amazon.com/cloudfront).
1. In the list of **CloudFront Distributions**, find the relevant distribution and copy the 14-letter ID - let's say the value is **CLOUDFRONTID12**.

#### Extract CICD user credentials

Finally, the user credentials:
1. In AWS, **in your my-domain-dev-app** account, go to [**IAM**](https://console.aws.amazon.com/iam).
1. Open the **Users** section from the main menu.
1. Open the **cicd_frontend user** (or any user having (1) programmatic access (2) write access to the S3 bucket (3) CreateInvalidation access to the CloudFront distribution). We created this user in [[this tutorial|Populate an AWS environment account to prepare for a SPA deployment#Prepare CICD user for your frontend]].
1. Open the **Security credentials** tab and scroll down to the **Access keys** section.
1. Create an access key by clicking the **[Create access key]** button.
    1. Note the warning message _Never post your secret access key on public platforms, such as GitHub. This can compromise your account security._. Do not worry about this. We will not post our security credentials on GitHub. We will store them in our GitHub **secret values**.
    1. Copy the 20-letter **Access key ID** - let's say the value is **YOURACCESSKEY1111111**.
    1. Show and copy the 40-character **Secret access key** - let say the value is **YourSecretAccessKey+123456789012345678/K**.
1. The new access key can now be closed. **Be aware you will not be able to see your secret-access-key value ever again**. If this value is lost, another key will have to be regenerated.

You are now ready to go back to GitHub and create your development environment.

### Step 6: Create your development environment on GitHub

**Please be aware that creating a new environment in Github is only available for public Github repositories or paid plans.**

The following steps will have to be done for the three environments `dev-app`, `test-app` and `app`:

1. Go to **app._my-domain.org_** project in Github.
1. In the **Settings** tab, open the **Environments** section.
1. Click the **[New environment]** button.
1. To follow our naming convention, **[Configure environment]** named **`dev-app`** (respectively `test-app` and `app`).
1. You can now set up some **Environment protection rules**:
    - For the environment `dev-app`: I will **not** add any reviewer. This will be the "Automatic" trigger to deploy on the environment.
    - For the environment `test-app`: I will add my Github user as a reviewer. This will be the "Manual" trigger to deploy on the environment.
    - For the environment `app`:      I will add my Github user as a reviewer. This will be the "Manual" trigger to deploy on the environment.
1. Do not forget to click the **[save protection rules]** button.
1. In the **Environment secrets** section, add the following secrets:
    - **AWS_ACCESS_KEY_ID**: **YOURACCESSKEY1111111** (replace with extacted value).
    - **AWS_SECRET_ACCESS_KEY**: **YourSecretAccessKey+123456789012345678/K** (replace with extacted value).
    - **AWS_S3_BUCKET**: **static.dev-app._my-domain.org_** (replace with extacted value).
    - **AWS_CLOUDFRONT_DISTRIBUTION_ID**: **CLOUDFRONTID12** (replace with extacted value).

### Step 7: Deploy

Once the Build step is complete (for all 3 environments), this step will download the build archive, set up the AWS CLI, and finally push the relevant archive to the relevant S3 bucket and invalidate the Cloudfront distribution exposing the SPA.

It will run these steps for each of the 3 environments.

```yaml
  # A: Deploy to the different environments
  # Once all the builds are successful, this job downloads 
  # the created artifact and deploys it to AWS. Once 
  # the deployment is done, it will also invalidate the 
  # CloudFront distribution to make sure changes are
  # propagated 
  Deploy:
    strategy:
      matrix:
        env_to_deploy: [ dev-app, test-app, app ]
    runs-on: ubuntu-latest  
    needs: Build
    environment: ${{ matrix.env_to_deploy}}
    steps:
      - name: Download code
        uses: actions/download-artifact@v3
        with:
          name: build-${{ matrix.env_to_deploy}}
          path: build-directory
      - name: Setup AWS CLI
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-1 # Update this depending on the region used
      - run: echo "Deploy to S3."
      - run: aws s3 sync --delete --exact-timestamps build-directory s3://${{ secrets.AWS_S3_BUCKET }}
      - run: echo "Invalidate CloudFront distribution."
      - run: aws cloudfront create-invalidation --distribution-id ${{ secrets.AWS_CLOUDFRONT_DISTRIBUTION_ID }} --paths "/*"
      - run: echo "Deployment status - ${{ job.status }}."
```

### Step 8: Check pipeline and deploy to test-app and app

Your code can now be pushed: `git add .`, `git commit -m "Build and push to S3"`, `git push`.

When you go to the GitHub **Actions** tab and select the **Build and push to S3** workflow. You will see a very nice workflow:

![image](https://user-images.githubusercontent.com/22445374/191004340-2b1d624d-9281-4cb1-af92-f967248e2af9.png)

As you can see, the "Deploy (app)" and "Deploy (test-app)" are still "waiting for review". To do so, click on the **[Review deployments]** button, select which environments you want to _manually_ deploy, and click **[Approve and deploy]** button.

Here you are! Your CICD pipeline is done!

## tl;dr: I just care about the code

Well... if you already know how to do everything, here are all the jobs put together (Make sure you take action on the TODOs):
<details>
  <summary><strong>test-and-deploy.yaml</strong></summary>

```yaml
name: Test, build code and deploy my-domain.org
on: [push]
jobs:
  # Checkout:
  # The purpose of this job is to download the code and create an artifact 
  # that can be reused by the next steps.
  Checkout:
    runs-on: ubuntu-latest
    steps:
      - name: Check out code
        uses: actions/checkout@v3
      - name: Create an artifact from the code
        uses: actions/upload-artifact@v3
        with:
          name: application_code
          path: my-domain/* # TODO: Please update this based on the root of your SPA project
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
      - run: npm run test-cicd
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
  # A: Deploy to the different environments
  # Once all the builds are successful, this job downloads 
  # the created artifact and deploys it to AWS. Once 
  # the deployment is done, it will also invalidate the 
  # CloudFront distribution to make sure changes are
  # propagated 
  Deploy:
    strategy:
      matrix:
        env_to_deploy: [ dev-app, test-app, app ]
    runs-on: ubuntu-latest  
    needs: Build
    environment: ${{ matrix.env_to_deploy}}
    steps:
      - name: Download code
        uses: actions/download-artifact@v3
        with:
          name: build-${{ matrix.env_to_deploy}}
          path: build-directory
      - name: Setup AWS CLI
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-1 # Update this depending on the region used
      - run: echo "Deploy to S3."
      - run: aws s3 sync --delete --exact-timestamps build-directory s3://${{ secrets.AWS_S3_BUCKET }}
      - run: echo "Invalidate CloudFront distribution."
      - run: aws cloudfront create-invalidation --distribution-id ${{ secrets.AWS_CLOUDFRONT_DISTRIBUTION_ID }} --paths "/*"
      - run: echo "Deployment status - ${{ job.status }}."
```

</details>

-----
## What is next?

Now your application is building and is covered with continuous integration and continuous deployment. It is all on you to know what you want to do next. Enjoy coding your SPA!