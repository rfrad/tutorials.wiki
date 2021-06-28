## Who is this tutorial for?

For anyone who has an AWS account and needs to create an admin role for their users.

## Prerequisite

- You need to have created an AWS account. 
- The user you will create needs to have registered to an MFA application. This type of application allows them to secure an account using 2FA. This is typically a third-party application giving a temporary password to log in to a system. It helps to make sure that if your password gets stolen, your account stays secure. An application you could use for example is [Authy](https://authy.com).

## What technologies are we going to use?

You are going to use [AWS console](https://aws.amazon.com), and in particular, the amazon service **IAM** to create roles and users.

## What are the costs?

- Using AWS IAM is [free](https://aws.amazon.com/iam/)

-----

# Play time now!

In this tutorial, I am showing how to create an admin role for the account _my-domain_. Without stating the obvious here: please replace each occurrence of "_my-domain_" with your own organization name!

## Create admin role

The first step will be to create an admin role within your AWS account. The idea is that you should **never** have to log in with the root user to your AWS account. After this tutorial, your own user will be able to do everything you need within your account.

1. Login to the [AWS console](https://aws.amazon.com/) > **My Account** > **AWS Management Console**.
2. In the main menu bar, look for the **IAM** service.
3. Go to the **User groups** menu and click the **[Create group]** button.
4. The group name is going to be **superadmins**. This is a group of users that will have access to pretty much everything.
5. We do not have any users yet, so let's jump to the "Attach permissions policies" section.
6. In the **Attach permissions policies** section, select the policies **AdministratorAccess** and **Billing**. We might want to add extra policies later on, but at the moment, they are the 2 main ones.
7. Then press **[Create group]**.

If you open the created group and go to the permissions section, both **Billing** and **AdministratorAccess** should be listed.

## Give access to your billing information

This step is only mandatory if you want your IAM administrators to have access to your billing information. We are going to follow [AWS tutorial](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_billing.html?icmpid=docs_iam_console#tutorial-billing-step1) to activate this feature:

1. On the navigation bar, click your account name and then choose **My Account**.
1. Scroll down to the **IAM User and Role Access to Billing Information** section and click **Edit**.
1. Tick the **Activate IAM Access** option, then click **[Update]**.

Your **superadmins** now have access to your billing information.

## Create admin user (for you!)

1. In IAM, go to the **Users** menu and click [Add user].
2. Give your user a name. This is going to be their/your login.
3. In terms of access, **Programmatic access** would typically be given to tools that will call AWS APIs (like a CICD tool for example) or to a developer. **AWS Management Console access** is for a UI access; what we are doing right now. I want my user to have both. Just pick what is best for you.
4. Set your password security requirements and continue.
5. Select the group **superadmins** (or any others you have created if you prefer).
6. You can add tags if you want. But to be honest, my AWS knowledge is not deep enough to explain their value.
7. Review and [Create user]

## Share details with your user

Now, you need to share the following details with your user:
1. Their user name
2. Their temporary password
3. The account ID. You can find it by clicking on the top right of your AWS console **_my-domain_** > It is the 12-digit number located right of **My Account**. If [you have defined an alias to your account](/rfrad/project_setup/wiki/Create-your-AWS-account#create-an-account-alias), you can share the alias instead. It will be much easier to remember for your user.

## Login using your new user

You can now either log out or open a new browser and log in with your new user.

1. Go to [AWS console](https://aws.amazon.com/), **My Account** > **AWS Management Console**
2. Select **IAM user**
3. Enter your account ID (This is the 12-digit number you just extracted) or account alias, your username, and your password. 

Welcome to your own account!

## Activate 2FA for user

Now obviously, you know what we have to do. Setup to 2FA for this user! We are going to follow the same steps as when we did set up the main account: 

1. On the top right of the page, click on your account name **<YOUR_USER_NAME> @ <12-DIGIT_ACCOUNT_ID OR ALIAS>** > **My Security Credentials**. 
2. Scroll down to the **Multi-factor authentication (MFA)** section. 
3. Click **Assign MFA device**.
4. Considering you have an MFA application (mentioned in the [prerequisite](#prerequisite)), select **Virtual MFA device** and **Continue**.
5. If you are using Authy, open the application on your phone, on the top-right menu select **Add Account** and **Scan QR Code**. Go back to AWS and click **Show QR code**. Authy will ask you to give a name to this connection. I personally put "AWS <ACCOUNT_ALIAS>:<YOUR_USER_NAME>".
6. Authy is then going to show a 6-digit code. write it down in the AWS **MFA Code 1** field. Wait for 30 seconds that the code changes, write the new code in the **MFA Code 2** field. Then press **Assign MFA**.
7. Well done! Your AWS is secured.
