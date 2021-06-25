## Who is this tutorial for?

An AWS organization is a set of accounts managed by AWS. Creating a specific account (I will call them subaccounts) for each of your environments is a good way to have a clean architecture. This was recommended by a DevOps contractor I worked with in the past and did help me quite a lot with not having to deal with an account getting huge due to all the services being duplicated everywhere. 

As a first step, this tutorial is for someone who already has an AWS account and wants to create another account in their AWS organisation. 

[The second part of this tutorial](/rfrad/project_setup/wiki/Populate-an-AWS-environment-account-to-prepare-for-a-serverless-application) will show you how to populate this account to be "deployment-ready" for a serverless project. This second step is not mandatory if you only want a subaccount, but is highly recommended if you want to continue following these tutorials until you are at a stage you just have to develop your application. 

## Prerequisite

For this tutorial, you need to have a running AWS account. You also need your IAM user to have admin permissions. If you need help setting these up, you can find here how to [create your AWS account](/rfrad/project_setup/wiki/Create-your-AWS-account) or how to [create an admin user in AWS](/rfrad/project_setup/wiki/Create-admin-users-in-AWS).

You also need to have access to your email system and be able to create aliases to your email address. If you need help to set up your email account (with Google), you can follow [this tutorial](/rfrad/project_setup/wiki/Create-Google-workspace-account-and-register-your-domain).

## What technologies are we going to use?

We are going to use [Google admin](https://admin.google.com/) to create an alias to the admin email address, and the [AWS console](https://eu-west-3.console.aws.amazon.com/console/) to set up the account and the services. 

## What are the costs?

- Creating another account in your AWS organization is free.

-----
# Play time now!

In this tutorial, I am showing how to create an account in my organization. My root account is called _my-domain_ and my main domain is _my-domain.org_. Without stating the obvious here: please replace each occurrence of "_my-domain_" with your own domain name!

## Overview of your architecture

You currently have an AWS root account. The idea here is to create an account in your AWS organization for each of your environments.

I want my production front-end to be exposed on **app._my-domain.org_** and my production back-end on **api._my-domain.org_**. Feel free to change those, but I strongly recommend you keep the same pattern for all your environments. As your product grows, you will probably end up needing a DevOps engineer helping you automate everything, and consistency in this case is very important to help them take over the project. Once they have joined and automated this process, running this entire tutorial will only take a few seconds.

So my rule is the following one: my application subdomain (`dev-app`, `app` etc) is the same as my AWS account alias suffix and as my email address prefix. That means my DevOps engineer will only need to configure one parameter, and everything will be the same across my different environments.

The different accounts I want to create are the following ones: 

| environment    | AWS account alias    | account email address          | front-end                | back-end                 |
|----------------|----------------------|--------------------------------|--------------------------|--------------------------|
| _root account_ | _my-domain_          | admin@_my-domain.org_          | N/A                      | N/A                      |
| production     | _my-domain_-app      | app.admin@_my-domain.org_      | app._my-domain.org_      | api._my-domain.org_      |
| test           | _my-domain_-test-app | test-app.admin@_my-domain.org_ | test-app._my-domain.org_ | test-api._my-domain.org_ |
| dev            | _my-domain_-dev-app  | dev-app.admin@_my-domain.org_  | dev-app._my-domain.org_  | dev-api._my-domain.org_  |
    
## Create an email address alias

The first step is to create an email address for our new environment. However, we do not want to have to pay for a new Google user just for being able to create a new AWS account. So let's create a (free) alias on our admin email address. You could potentially use admin+dev-app@_my-domain.org_ but I am less of a fan of this approach as there is no way to keep track of which value you actually wrote after the "+" (here "+dev-app"). 
1. Go to your **[Google admin](https://admin.google.com/)** console and log in as **admin@_my-domain.org_**.
2. Click on **Users** and open **admin@_my-domain.org_**.
3. Open the **User information** and scroll down to the **Alternate email addresses (email alias)** section.
4. Click on **Alternate email** and write **dev-app.admin@_my-domain.org_**.
5. **Save** the change.

You can now receive emails on admin@_my-domain.org_ and on dev-app.admin@_my-domain.org_. 

## Create an AWS Organization

**If you do not have an organization yet**, you will have to create one.

1. Sign in to your [AWS Organization console](https://console.aws.amazon.com/organizations) with your admin user (that you created [here](/rfrad/project_setup/wiki/Create-admin-users-in-AWS)).
2. **If you do not have one already**, click the **[Create an organization]** button.
3. Go to your **admin@_my-domain.org_** mailbox and **Verify your email address** via the email AWS just sent you.

Your organization is created. You should now see a tree being displayed, with a "Root" and the account _my-domain_ flagged as "management account".

## Create an AWS account in your AWS organization
### Create an account

You can now create your AWS account for your dev environment. We are going to follow this [AWS tutorial](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_create.html#orgs_manage_accounts_create-new) to get there.

1. Sign in to your [AWS Organization console](https://console.aws.amazon.com/organizations) with your admin user (that you created [here](/rfrad/project_setup/wiki/Create-admin-users-in-AWS)).
2. On your left menu, click **AWS accounts**, then click the **[Add an AWS account]** button.
    - **AWS account name**: **_my-domain_-dev-app**.
    - **Email address of the account's owner**: `dev-app.admin@my-domain.org` (The email address we create in step [Create an email address alias](/rfrad/project_setup/wiki/Create-a-(sub)-account-in-AWS#create-an-email-address-alias)).
    - **IAM role name**: `admins`. You do not need to rename this role, but **you will need to remember it and use it each time you log in to this account**. I personally find `admins` much more user-friendly than the default value `OrganizationAccountAccessRole`. <ins>Just make sure you always use the same name each time you create a new account</ins>.
3. Finish the account creation by clicking **[Create AWS account]**. This action will take a few minutes, but you will eventually see your _my-domain_-dev-app account appear in your account list.
4. Written in tiny winy below your new account _my-domain_-dev-app, you will see a 12-digit number. This is the ID of the new account. Save this number for the next step.

### Login to your environment account

You can now log in to your dev account. You first need to be logged in to your master account to be able to access your dev account. 

1. Once logged in to your master account.
2. Click on your **_username@my-domain_** on the top right of your AWS console, then click **Switch Roles**. The first time you do so, you might have to click again a **[Switch roles]** button on a welcome page.
3. Fill in the switch-roles form:
    - **Account**: The 12-digit number you saved during the previous step.
    - **Role**: `admins`. This is the role you defined when creating the account. If you did not modify it, the default value is `OrganizationAccountAccessRole`.
    - **Display Name**: As you prefer. I will write _my-domain_-dev-app.
    - **Color**: As you prefer here as well. With the display name, they will be displayed together as a shortcut under your _username@my-domain_ menu. I personally like Blue for dev, Green for test/pre-prod, Red for production. Fill free to have your own colour code.
4. Click the **[Switch Role]** button.

Welcome to your _my-domain_-dev-app account! 

### Create an account alias
#### Create the alias

Logging in with the 12-digit account ID was fun, but I doubt I will remember it from one time to the next. Let's create an alias for this account to help us next time we come here.

1. Make sure you have just logged in to your _my-domain_-dev-app account.
2. On the top menu of the console, go to the **IAM** service, in the **Dashboard** section.
3. Look for the **Sign-in URL for IAM users in this account** and click the **[Customize]** button located at the right of your environment account URL. 
4. Enter the **Preferred alias**: `my-domain-dev-app`.
5. Click **[Create alias]**.

You can now log in to this account using its alias. Let's try to do so.

#### Go back to the master account

To go back to the master account, click on the blue button, top-right of your console: **my-domain-dev-app** > **Back to <YOUR_USER_NAME>**. Here you are. Back to the master account.

#### Return to the dev environment account using the alias

Let's retake the same steps as we previously took:

1. Click on your **_username@my-domain_** on the top right of your AWS console, then click **Switch Roles**.
3. Fill in the switch-roles form:
    - **Account**: The account alias: `my-domain-dev-app`.
    - **Role**: `admins`. 
    - **Display Name**: _my-domain_-dev-app.
    - **Color**: Blue.
4. Click the **[Switch Role]** button.

Welcome back to your dev account! And as you can see, the alias is much easier to remember than the id.

-----
## What is next?

You now have created an **empty** account for your development environment. The biggest part of the work starts now. You need to prepare this environment to be deployment-ready. The next steps will only be needed if you have an architecture similar to the one I will set up (by following the next tutorials). The idea will be to have: 
- A frontend website hosted in S3 and exposed via a Cloud Front distribution.
- A serverless backend using lambdas and API Gateway. It will be deployed using SAM CLI.

In any case, even if you do not use this architecture, I will recommend you create your projects and make sure they can be deployed to the dev environment before you create any new environment accounts. That will prevent you from having to modify all of them because some of the steps were missing in your setup.

Getting your environment "deployment-ready" with a serverless architecture is available in [the next tutorial](/rfrad/project_setup/wiki/Populate-an-AWS-environment-account-to-prepare-for-a-serverless-application).