## Who is this tutorial for?

This tutorial is for anyone who wants their AWS account to be "deployment-ready". It assumes you are deploying a serverless backend and a SPA frontend in S3.

## Prerequisite

You will need to have created a specific account for one of your environments. This tutorial is actually the next step, right after [creating an AWS account for an environment](/rfrad/project_setup/wiki/Create-a-(sub)-account-in-AWS/).

## What technologies are we going to use?

The AWS console. We will manipulate quite a few services in there, including (but not limited to!):
- S3: to store the SPA.
- Route 53: to register the environment name.
- CloudFront: to expose the SPA.
- IAM: to create a user for the CICD.

## What are the costs?

- We will create a subdomain for this account. Maintaining this subdomain via AWS (Route 53) costs [$0.50/month/domain](https://aws.amazon.com/route53/pricing/).

-----
# Play time now!

In this tutorial, I am showing how to populate the account used for a development environment. I will use the account alias _my-domain-dev-app_. Without stating the obvious here: please replace each occurrence of "_my-domain_" with your own account name!

## Overview of your architecture

You currently have an AWS root account, managing your domain name, and an AWS account for your dev environment.

I want my production front-end to be exposed on **app._my-domain.org_** and my production back-end on **api._my-domain.org_**. Feel free to change those, but I strongly recommend you keep the same pattern for all your environments. As your product grows, you will probably end up needing a DevOps engineer helping you automate everything, and consistency in this case is very important to help them take over the project. Once they have joined and automated this process, running this entire tutorial will only take a few seconds.

The different accounts I want to create are the following ones: 

| AWS account alias    | account email address          | environment    | front-end                | back-end                 |
|----------------------|--------------------------------|----------------|--------------------------|--------------------------|
| _my-domain_          | admin@_my-domain.org_          | _root account_ | N/A                      | N/A                      |
| _my-domain_-app      | app.admin@_my-domain.org_      | production     | app._my-domain.org_      | api._my-domain.org_      |
| _my-domain_-test-app | test-app.admin@_my-domain.org_ | test           | test-app._my-domain.org_ | test-api._my-domain.org_ |
| _my-domain_-dev-app  | dev-app.admin@_my-domain.org_  | dev            | dev-app._my-domain.org_  | dev-api._my-domain.org_  |

## Prepopulate your account to be deployment-ready
### Prepare the front-end
#### Create a subdomain for the environment
1. env dev -> create new hosted zone dev-app._my-domain.org_
2. Replicate NS from dev to master
#### Create an S3 bucket
#### Create a CloudFront distribution
#### 
### Prepare the back-end
#### Create a subdomain for the environment
1. env dev -> create new hosted zone dev-api._my-domain.org_
2. Replicate NS from dev to master
### Prepare the CI/CD user

-----
## What is next?

/// You are now here ///. /// Next step is to go there ///.