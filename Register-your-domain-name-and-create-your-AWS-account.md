# Registering your domain name and creating your AWS account

## Who is this tutorial for?

For anyone who wants to register their domain name, create an email address for this domain and activate their AWS account. Basically: the founder of a SaaS business on minute 2 of day 1.

## What technologies are we going to use?

For this tutorial, we are going to use [Google workspace](https://workspace.google.com/) to buy the domain and create an email address. 

Quite a few companies/DevOps will recommend to use an external 3rd-party tool to register the domain name. That allows to manage your domain independently of your cloud provider and usually, the user interface is much simpler. A very common tool to use is [GoDaddy](https://uk.godaddy.com/) for example. As mentioned in the [preamble](https://github.com/rfrad/project_setup/wiki) however, I want to limit the number of tools I use. This helps me keep all my costs at the same place. 

## What are the costs?

- Google workspace charges per email address. It is approximately [£5 per month per email address](https://workspace.google.com/pricing.html) for the cheapest option. In this tutorial, we need only one email address.
- Opening an AWS account is free.
- The domain name is billed annually and its price depends on its extension. It usually varies between $7/year and $30/year depending on the extension of your domain name. 
- Maintaining your domain via AWS (Route 53) costs roughly $0.60/month.

## Prerequisite

You will need to register to an MFA application, in particular when creating your AWS account. An application you could use is for example [Authy](https://authy.com/). 

## What are the steps?

Let's create our Trello/Jira/any_other_system tickets:
- Open Google workspace account and buy domain
- Open AWS account
- Set up AWS to manage the domain

All these steps are of course for someone starting from scratch. You might already have an AWS account, or a work email address. In this case, just cherry-pick the steps you need.

In this tutorial, I am showing how the account for petitgouter.org has been created. Without stating the obvious here: please replace each occurrence of "petitgouter.org" by your own domain name!

## Play time now!
### Open Google workspace account and buy domain
#### Create account and buy domain

The very first step is to open your Google account and create your email address. In the process, Google workspace will offer you to buy your domain. This is the easy approach we are going to take. 

1. Go to [Google workspace](https://workspace.google.com/) and click the [Get started] button. In the first step, just fill up the **name/location/size of your business**.

2. The second step asks for the **admin details** of the account, just fill up the names/second email address. You will have to verify this email address later.

3. It is now time to **buy your domain**. To the question "Does your business have a domain?", answer "No, I need one". Then pick your domain - that is available!

4. **Define your email address**. The first email address I recommand you create is admin@petitgouter.org. This will be the email address with the most previleges. This is for example the one you are going to use to create the AWS accounts. If for whatever reason you leave your company, this will be the email address that stays here. Later on, you will be able to create a second email address for you and for any members of your team.

5. At this stage you have to "Review your payment plan" with a Business Standard plan. The idea for this tutorial is to spend as little as possible. Just press "next". If you want to save costs, you will be able to revert to a "Business Starter" plan before the end of this tutorial.

6. **Review and check out.** You should have a "Business Standard" plan (charged monthly) and a "Domain petitgouter.org" (charged yearly). At the bottom of the page, make sure the option "Automatically renew my domain registration every year" is selected. Buying expired domains and reselling then for ridiculous amounts of money to their original owner is a very famous sport and you do not want to end up in this displeasing situation. I personally also check the option "Make my domain registration info private". A small info popup explains what selecting this option implies. 
In terms of selecting a domain registerer, I will pick **Google Domains**. Out of laziness again, I want to make sure I deal with as few tools as possible. Google will then be in charged for both my domain and my company email addresses.
Once all this is checked, fill up your card details and continue.

7. You now have to validate your second email address (the one you gave on step 2.). Go to your emails and click the link that has been sent to you via email.

8. Congrats! your google account has been created! 

9. Now, if you want to move to a "Business Starter" plan, you will have to [[Continue to the admin console](https://admin.google.com/)]. In the **Billing** section, **Manage your subscription**. Open your **Google Workspace Business Standard** and click the **Upgrade or downgrade** button. You can now switch to a **Google Workspace Business Starter**.

#### Activate 2FA

Before finishing this step, please [activate the 2FA](https://support.google.com/accounts/answer/185839?co=GENIE.Platform%3DDesktop&hl=en)! This email address will be your main one for your AWS account. It is just **super** sensitive. 
1. Go to your [your google account](https://myaccount.google.com/)
2. Click **Security**
3. In the **Signing in to Google** section, open **2-Step Verification** and Get started.
4. You will be asked a phone number, and to write down a code sent to you by text. And that's it.

You will now need your password AND your phone to login. This is a bit annoying, but this is much more secure.

As an admin, I would recommend you actually enforce every team member of your company to activate the 2FA. But this is on you.

### Open AWS account
#### Create account

Now you have an email address, let's create your AWS account. 

First, go to to the [AWS console](https://aws.amazon.com/) and click [Create an AWS account](https://portal.aws.amazon.com/gp/aws/developer/registration/index.html).
1. Enter your email address (admin@petitgouter.org), the AWS account name (petitgouter) and a password (I let you be imaginative here).
2. Fill up contact details
3. Fill up payment details
4. Check your phone number
5. Take the support that suits you (The free one for me!)

Welcome to your AWS account! Now, let's activate the 2FA!

#### Activate 2FA for root user

Yep! As per your email address, the 2FA is just **super** important. So now you have created your account, just login with your root user. We are going to follow [the tutorial provided by Amazon (section "Enable a virtual MFA device for your AWS account root user (console)")](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_virtual.html) to activate it: 

1. Go to [AWS console](https://aws.amazon.com/)

2. On the top right of the page, click on your account name **petitgouter** > **My Security Credentials**. Then expand the **Multi-Factor Authentication (MFA)** accordion. 

3. Click **Activate MFA**.

4. Considering you have an MFA application (mentioned in the [prerequisite](#prerequisite)), select **Virtual MFA device** and **Continue**.

5. If you are using Authy, open the application on your phone, on the top right menu select **Add Account** and **Scan QR Code**. Go back to AWS and click **Show QR code**. Authy will ask you to give a name to this connection. I personally put "AWS root:petitgouter".

6. Authy is then going to show a 6 digit code. write it down in the AWS **MFA Code 1** field. Wait for 30 seconds that the code changes, write the new code in the **MFA Code 2** field. Then press **Assign MFA**.

7. Well done! Your AWS is secured :)

### Set up AWS to manage the domain