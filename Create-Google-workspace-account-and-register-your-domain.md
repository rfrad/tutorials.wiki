## Who is this tutorial for?

For anyone who wants to register their domain name and create an email address for this domain. Basically: the founder of a SaaS business on minute 2 of day 1 - after they prepared their coffee.

## Prerequisite

None. We are on minute 2 of day 1 of our startup.

## What technologies are we going to use?

For this tutorial, we are going to use [Google workspace](https://workspace.google.com/) to buy the domain and create an email address. 

Quite a few companies/DevOps will recommend using an external 3rd-party tool to register the domain name. That allows you to manage your domain independently of your cloud provider and usually, the user interface is much simpler. A very common tool to use is [GoDaddy](https://uk.godaddy.com/) for example. As mentioned in the [preamble](/rfrad/project_setup/wiki) however, I want to limit the number of tools I use. This helps me keep all my costs at the same place. 

## What are the costs?

- Google workspace charges per email address. It is approximately [£5 per month per email address](https://workspace.google.com/pricing.html) for the cheapest option. In this tutorial, we need only one email address.
- The domain name is billed annually and its price depends on its extension. It usually varies between $7/year and $30/year depending on the extension of your domain name. 

-----

# Play time now!

In this tutorial, I am showing how the account for _my-domain.org_ has been created. Without stating the obvious here: please replace each occurrence of "_my-domain.org_" with your own domain name!

## Create an account and buy domain

The very first step is to open your Google account and create your email address. In the process, Google workspace will offer you to buy your domain. This is the easy approach we are going to take. 

1. Go to [Google workspace](https://workspace.google.com/) and click the [Get started] button. In the first step, just fill up the **name/location/size of your business**.

2. The second step asks for the **admin details** of the account, just fill up the names/second email address. You will have to verify this email address later (on step 7).

3. It is now time to **buy your domain**. To the question "Does your business have a domain?", answer "No, I need one". Then pick your domain. You might have to give it a few tries before you find a domain that is actually available.

4. **Define your email address**. The first email address I recommend you create is admin@_my-domain.org_. This will be the email address with the most privileges. This is for example the one you are going to use to create the AWS accounts. If for whatever reason you leave your company, this will be the email address that stays here. Later on, you will be able to create a second email address for you and for any members of your team.

5. At this stage you have to "Review your payment plan" with a Business Standard plan. Just press "next". If you want to save costs, you will be able to revert to a "Business Starter" plan before the end of this tutorial.

6. **Review and check out.** You should have a "Business Standard" plan (charged monthly) and a "Domain _my-domain.org_" (charged yearly). At the bottom of the page, make sure the option "Automatically renew my domain registration every year" is selected. Buying expired domains and reselling them for ridiculous amounts of money to their original owner is a very famous sport and you do not want to end up in this displeasing situation. I personally also check the option "Make my domain registration info private". A small info popup explains what selecting this option implies. 
In terms of selecting a domain registerer, I will pick **Google Domains**. Out of laziness again, I want to make sure I deal with as few tools as possible. Google will then be in charge of both my domain and my company email addresses.
Once all this is checked, fill up your card details and continue.

7. You now have to validate your second email address (the one you gave in step 2.). Go to your emails (from your secondary email address account) and click the link that has been sent to you.

8. Congrats! your google account has been created! 

9. Now, if you want to move to a "Business Starter" plan, you will have to [[Continue to the admin console](https://admin.google.com/)] and login as admin@_my-domain.org_. In the **Billing** section, **Manage your subscription**. Open your **Google Workspace Business Standard** and click the **Upgrade or downgrade** button. You can now switch to a **Google Workspace Business Starter**.

## Activate 2FA

Before finishing this tutorial, please [activate the 2FA](https://support.google.com/accounts/answer/185839?co=GENIE.Platform%3DDesktop&hl=en)! This email address will be your main one for your Google account. It is just **super** sensitive. Activating the 2FA will add an extra layer of security when accessing this account.

1. Go to your [your google account](https://myaccount.google.com/) and login as admin@_my-domain.org_
2. Click **Security**
3. In the **Signing in to Google** section, open **2-Step Verification** and Get started.
4. You will be asked a phone number, and to write down a code sent to you by text. And that's it.

You will now need your password AND your phone to log in. This is a bit annoying, but this is much more secure. Please note that you can add multiple phone numbers to the 2FA. That will help you make sure you are not the only person able to access this email address. 

As you are the admin of this Google account, I would recommend you actually enforce every team member of your company to activate the 2FA on their email address when you create it for them. 

So here it is. You now have bought your domain and have set up your admin email address.

-----

## What is next?

If you want to create an AWS account, your next step might be to [Open your AWS account](/rfrad/project_setup/wiki/Create-your-AWS-account).