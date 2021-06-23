# Who is this tutorial for?

For anyone who wants open their AWS account. Basically: the CTO of a SaaS business right after they registered their domain name and created their admin email address.

# Prerequisite

You need to have an admin email address. [This tutorial](/rfrad/project_setup/wiki/Create-Google-workspace-account-and-register-your-domain) will help you setting it up if you need to.

You also need to register to an MFA application. This type of applications allows you to secure an account using [2FA](https://en.wikipedia.org/wiki/Multi-factor_authentication). This is typically a third-party application giving a temporary password to log in to a system. It helps making sure that if your password gets stolen, your account stays secured. An application you could use for example is [Authy](https://authy.com/). 

# What technologies are we going to use?

For this tutorial, we are going to use [AWS console](https://aws.amazon.com/).

# What are the costs?

- Opening an AWS account is free.

# Play time now!

In this tutorial, I am showing how the account for _my-domain.org_ has been created. Without stating the obvious here: please replace each occurrence of "_my-domain.org_" by your own domain name!

## Create account

First, go to to the [AWS console](https://aws.amazon.com/) and click [Create an AWS account](https://portal.aws.amazon.com/gp/aws/developer/registration/index.html).

1. Enter your email address (admin@_my-domain.org_), the AWS account name (_my-domain_) and a password (I let you be imaginative here).
2. Fill up contact details
3. Fill up payment details
4. Check your phone number
5. Take the support that suits you (The free one for me!)

Welcome to your AWS account! Now, let's activate the 2FA!

## Activate 2FA for root user

Yep! As per your email address, the 2FA is just **super** important. So now you have created your account, just login with your root user. We are going to follow [the tutorial provided by Amazon (section "Enable a virtual MFA device for your AWS account root user (console)")](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_virtual.html) to activate it: 

1. Go to [AWS console](https://aws.amazon.com/)

2. On the top right of the page, click on your account name **_my-domain_** > **My Security Credentials**. Then expand the **Multi-Factor Authentication (MFA)** accordion. 

3. Click **Activate MFA**.

4. Considering you have an MFA application (mentioned in the [prerequisite](#prerequisite)), select **Virtual MFA device** and **Continue**.

5. If you are using Authy, open the application on your phone, on the top right menu select **Add Account** and **Scan QR Code**. Go back to AWS and click **Show QR code**. Authy will ask you to give a name to this connection. I personally put "AWS root:_my-domain_".

6. Authy is then going to show a 6 digit code. write it down in the AWS **MFA Code 1** field. Wait for 30 seconds that the code changes, write the new code in the **MFA Code 2** field. Then press **Assign MFA**.

7. Well done! Your AWS is secured :)

# What is next?

AWS "[strongly recommends that you do not use the root user for your everyday tasks](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html)". So I would recommend you to [create yourself and admin user](https://github.com/rfrad/project_setup/wiki/Create-admin-users-in-AWS).

If you followed the previous tutorials, you currently have your domain registered with Google domain, but still unknown to AWS. To make sure AWS knows about this domain and is able to configure your different applications. Your next step might also be to [Manage your Google domain using AWS Route 53](/rfrad/project_setup/wiki/Manage-your-Google-domain-using-AWS-Route-53)