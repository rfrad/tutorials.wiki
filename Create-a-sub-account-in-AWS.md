## Who is this tutorial for?

Creating a subaccount for each of your environments is a good way to have a clean architecture. This is recommended by the few DevOps contractors I worked with in the past and did help me quite a lot with not having to deal with an account getting huge due to all the services being duplicated everywhere. 

As a first step, this tutorial is for someone who already has an AWS account and wants to create another account in their AWS organization. 

It will then show you how to populate this account to be "deployment-ready" for a SaaS project. This second step is not mandatory if you only want a subaccount, but is very recommended if you want to continue reading these tutorials until you are at a stage you just have to develop your application. 

## Prerequisite

For this tutorial, you need to have a running AWS account. You also need your IAM user to have admin permissions. If you need help setting these up, you can find here how to [create your AWS account](/rfrad/project_setup/wiki/Create-your-AWS-account) or how to [create an admin user in AWS](/rfrad/project_setup/wiki/Create-admin-users-in-AWS).

You also need to have access to your email system and be able to create aliases to your email address. If you need help to set up your email account (with Google), you can follow [this tutorial](/rfrad/project_setup/wiki/Create-Google-workspace-account-and-register-your-domain).

## What technologies are we going to use?

We are going to use [Google admin](https://admin.google.com/) to create an alias to the admin email address, and the [AWS console](https://eu-west-3.console.aws.amazon.com/console/) to set up the account and the services. 

## What are the costs?

- Creating another account in your AWS organization is free.
- We will create a subdomain for this account. Maintaining this subdomain via AWS (Route 53) costs [$0.50/month/domain](https://aws.amazon.com/route53/pricing/).

-----
# Play time now!

In this tutorial, I am showing how to create an account in my organization. My root account is called _my-domain_ and my main domain is _my-domain.org_. Without stating the obvious here: please replace each occurrence of "_my-domain_" with your own domain name!

## Overview of your architecture

You currently have an AWS root account. The idea here is to create an account in your AWS organisation for each of your environements.

I want my production front-end to be exposed on **app._my-domain.org_** and my production back-end on **api._my-domain.org_**. Feel free to change those, but I strongly recommend you keep the same pattern for all your environments. As your product grows, you will probably endup needing a DevOps engineer helping you automate everything, and consistency in this case is very important to help them take over the project. Once they have joined and automated this process, running this entire tutorial will only take a few seconds.

The different accounts I want to create are the following ones: 

| AWS account alias    | account email address          | environment    | front-end                | back-end                 |
|----------------------|--------------------------------|----------------|--------------------------|--------------------------|
| _my-domain_          | admin@_my-domain.org_          | _root account_ | N/A                      | N/A                      |
| _my-domain_-app      | app.admin@_my-domain.org_      | production     | app._my-domain.org_      | api._my-domain.org_      |
| _my-domain_-test-app | test-app.admin@_my-domain.org_ | test           | test-app._my-domain.org_ | test-api._my-domain.org_ |
| _my-domain_-dev-app  | dev-app.admin@_my-domain.org_  | dev            | dev-app._my-domain.org_  | dev-api._my-domain.org_  |
    
## Create an email address alias

The first step is to create an email address for our new environment. However, we do not want to have to pay for a new Google user just for being able to create a new AWS account. So let's create a (free) alias on our admin email address. You could potentially use admin+dev-app@_my-domain.org_ but I am less of a fan of this approach as there is no way to keep track of which value you actually wrote after the "+" (here "+dev-app"). 
1. Go to your **[Google admin](https://admin.google.com/)** console and log in as **admin@_my-domain.org_**.
2. Click on **Users** and open **admin@_my-domain.org_**.
3. Open the **User information** and scroll down to the **Alternate email addresses (email alias)** section.
4. Click on **Alternate email** and write **dev-app.admin@_my-domain.org_**.
5. **Save** the change.

You can now receive email on admin@_my-domain.org_ and on dev-app.admin@_my-domain.org_. 

## Create AWS account in your AWS organization

https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_create.html

## Step 3

-----
## What is next?

/// You are now here ///. /// Next step is to go there ///.