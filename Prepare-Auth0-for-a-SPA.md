## Before we start

This tutorial is for anyone who wants to add a login system to their SPA without implementing the entire backend to manage users. Auth0 is a SaaS platform helping developers implement login within a few hours. In this tutorial, we will set up Auth0 tenants to get ready to implement a login system in our application.

## Prerequisite

For this tutorial, we only need an email address. We will create multiple Auth0 tenants with this email address being the admin. We do not need anything else.

## What technologies are we going to use?

- [Auth0](https://auth0.com/).

## What are the costs?

A basic account (tenant) in Auth0 [is free](https://auth0.com/pricing). If we want to scale up (more developers managing Auth0, more connections etc, the price starts at $23/tenant/month.

-----
# Play time now!

In this tutorial, I am showing how to set up an account (a tenant) in Auth0 for the application app._my-domain.org_. Without stating the obvious here: please replace each occurrence of "_my-domain.org_" with your own domain name!

## What we want to achieve

In Auth0, a tenant is similar to an account. It allows managing **users**, who will use **applications** to contact **APIs**.

I would recommend creating one tenant per environment for your application. Auth0 offers the ability to create [actions](https://auth0.com/docs/customize/actions). They are bits of code that run each time a user logs in (or logs out, or registers, etc). These actions are tenant-specific and will be applied for each of the applications defined in the tenant. Therefore, having one tenant per environment allows making sure no action needed in our development environment will impact a production environment.

In this tutorial, I will show how to create one single tenant, including one application (my SPA). It will have to be replicated 3 times to configure one tenant per environment.

Here is the naming convention I will follow for each of these tenants:

| **Environment** | dev-app                  | test-app                  | app                  |
|-----------------| :---: | :---: | :---: |
| **Tenant**      | dev-_my-domain_          | test-_my-domain_          | _my-domain_          |
| **Application** | dev-app._my-domain.org_  | test-app._my-domain.org_  | app._my-domain.org_  |

## Create an account

To create an Auth0 account, go to [https://auth0.com/](https://auth0.com/), then click the [Sign up] button. This will load a form to create your admin user. I personally used the [Continue with Google] button. This launches a series of questions. Once all are answered, a tenant (with a name similar to **dev-abcdefgh** has been created. I find this name way too complicated to remember. I will therefore create my 3 other tenants, set them up, then delete this automatically created account.

## Create a new tenant

On the top left menu, click on the current tenant name. A select menu will open. From there, click [Create tenant]. A popup opens where the name of the tenant needs to be provided, and the region where it is located needs to be chosen.

I will setup all my tenants in the EU and will name them as mentioned earlier:

| **Environment** | dev-app                  | test-app                  | app                  |
|-----------------| :---: | :---: | :---: |
| **Tenant**      | dev-_my-domain_          | test-_my-domain_          | _my-domain_          |

Once multiple tenants have been created, it is possible to switch between tenants by clicking on the top left menu, then selecting [Switch tenant] and finally selecting the relevant tenant to load.

## Create an application

The application will represent our front end. The applications are available from the main menu: **Applications** > **Applications**.

Once there, there should already be one application:
- The default one to manage the Auth0 tenant **Default App**.

I am going to create a new application for my SPA. To create it: click the [+ Create Application] button. Here is the naming convention I will follow:

| Environment     | dev-app                  | test-app                  | app                  |
|-----------------| :---: | :---: | :---: |
| **Tenant**      | dev-_my-domain_          | test-_my-domain_          | _my-domain_          |
| **Application** | dev-app._my-domain.org_  | test-app._my-domain.org_  | app._my-domain.org_  |

For this application, as I need this for my SPA, the application type will be a **Single Page Web Applications**.

Now the application is created, let's open it and configure the different key URLs for each of the applications. From the main menu: **Applications** > **Applications** > Click **X._my-domain.org_**.

The following URLs can be added:

| **Environment**            | dev-app                  | test-app                  | app                     |
|-----------------| :---: | :---: | :---: |
| **Tenant**                 | dev-_my-domain_          | test-_my-domain_          | _my-domain_             |
| **Application**            | dev-app._my-domain.org_  | test-app._my-domain.org_  | app._my-domain.org_     |
| **Application logo**       | <any url for the logo>   | <same as per dev-app>     | <same as per dev-app>   |
| **Application type**       | Single Page Application  | Single Page Application   | Single Page Application |
| **Application Login URI**  | https://dev-app._my-domain.org_  | https://test-app._my-domain.org_  | https://app._my-domain.org_  |
| **Allowed Callback URLs**  | https://dev-app._my-domain.org_, http://localhost:4200 | https://test-app._my-domain.org_  | https://app._my-domain.org_  |
| **Allowed Logout URLs**    | https://dev-app._my-domain.org_, http://localhost:4200 | https://test-app._my-domain.org_  | https://app._my-domain.org_  |
| **Allowed Web Origins**    | https://dev-app._my-domain.org_, http://localhost:4200 | https://test-app._my-domain.org_  | https://app._my-domain.org_  |
| **Allowed Origins (CORS)** | https://dev-app._my-domain.org_, http://localhost:4200 | https://test-app._my-domain.org_  | https://app._my-domain.org_  |

Everything else can be left as default. At the bottom of the page, press [Save Changes].

Congrats! The application is created. Make sure you know how to find the `Domain` and the `Client ID` of this application. It will be required to set up the login on the SPA.


-----
## What is next?

Now the application is configured in Auth0, it is possible to follow [the tutorials offered by Auth0 to setup an Auth0 authentication on an Angular application](https://auth0.com/blog/complete-guide-to-angular-user-authentication/). There will be [similar tutorials for React applications](https://auth0.com/docs/quickstart/spa/react/01-login).

