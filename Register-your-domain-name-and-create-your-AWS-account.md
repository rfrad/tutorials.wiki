# Registering your domain name and creating your AWS account

## Who is this tutorial for?

For anyone who wants to register their domain name, create an email address for this domain and activate their AWS account. Basically: the founder of a SaaS business on minute 2 of day 1.

## What technologies are we going to use?

For this tutorial, we are going to use GSuite (Google) to open an email address and AWS to register the domain name and validate the domain belongs to us. 

Quite a few companies/DevOps will recommend to use an external 3rd-party tool to register the domain name. That allows to manage your domain independently of your cloud provider. This is particularly interesting when your product grows and requires multiple cloud providers for different reasons. A very common tool to use is [GoDaddy](https://uk.godaddy.com/) for example. As mentioned in the [preamble](https://github.com/rfrad/project_setup/wiki) however, I want to limit the number of tools I use. This helps me keep all my costs at the same place. 

## What are the costs?

- GSuite charges per email address. It is approximately [£5 per month per email address](https://workspace.google.com/pricing.html) for the cheapest option. In this tutorial, we need only one email address.
- Opening an AWS account is free.
- The domain name is billed annually and its price depends on its extension. It usually varies between $7/year and $30/year depending on the extension of your domain name. Maintaining your domain via AWS (Route 53) costs roughly $0.60/month.

## What are the steps?

Let's create our Trello/Jira/any_other_system tickets:
- open AWS account
- buy domain
- open GSuite + create email address
- set admin email as AWS owner

All these steps are of course for someone starting from scratch. You might already have an AWS account, or a work email address. In this case, just cherry-pick the steps you need.

In this tutorial, I am showing how the account for XXX.org has been created. Without stating the obvious here: please replace each occurrence of "XXX.org" by your own domain name!

## Play time now!
### Open AWS account

Here we are a bit in a loop: We need an email address to open the AWS account and therefore get a domain, but we need the domain to open our GSuite account. My suggestion here is to open the AWS account with your personal email address, then, once you have full ownership of your GSuite, change the email address of your AWS master account. This is what we are going to do.

First, go to to the AWS console. There select


### Buy domain

The service managing domains in AWS is called "Route 53". In the main search bar, write Route 53 and select the service in the drop-down.

Welcome to Route 53. 

From the landing page, click the "Create domain" button. At this stage, just pick the domain name you want. As you can see in the drop-down, the price varies depending on the extension of your domain. 

Once you have picked, make sure you click "Renew automatically". Buying expired domains and reselling then for ridiculous amounts of money to their original owner is a very famous sport and you do not want to end up in this displeasing situation.

### Open GSuite + create email address

In progress

### Set admin email as AWS owner

In progress