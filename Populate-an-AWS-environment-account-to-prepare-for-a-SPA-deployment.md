## Before we start

This tutorial is for anyone who wants their AWS account to be "deployment-ready". It assumes you are deploying a SPA application in an S3 bucket.

Please note that, unlike the other tutorials, this one requires quite a few services to be synched. So please don't be afraid of the size, but plan quite a bit of time to complete it properly. 

## Prerequisite

You will need to have created a specific account for one of your environments. This tutorial is actually the next step, right after [[creating an AWS account for an environment|Create a (sub) account in AWS]].

This tutorial also considers you are already managing your domain name using Route 53 from your main account. 

A notion that could be interesting to know is the concept of [region in AWS](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/#Regions). In a nutshell, it is a geographic region in the world where groups of Amazon datacenters are located. Some services are Global (not linked to any region in particular), some others are region-specific (running on a specific region).

## What technologies are we going to use?

The AWS console. We will manipulate quite a few services in there, including (but not limited to!):
- S3: to host the SPA.
- Route 53: to register the environment name.
- CloudFront: to expose the SPA.
- IAM: to create a user that will deploy the SPA.

## What are the costs?

For each new environment account we configure:
- We will create 1 subdomain for the account where the SPA will be exposed. Maintaining these subdomains via AWS (Route 53) costs [$0.50/month/domain](https://aws.amazon.com/route53/pricing/).
- We will create a CloudFront distribution. You can check the pricing [here](https://aws.amazon.com/cloudfront/pricing/), but in my experience, it costs less than $1/month.
- We will host our website in S3. If your data is stored in Ireland, the cost is [lower than $0.03/GB/month](https://aws.amazon.com/s3/pricing/).

-----
# Play time now!

In this tutorial, I am showing how to populate the account used for a development environment. I will use the account alias _my-domain-dev-app_. Without stating the obvious here: please replace each occurrence of "_my-domain_" with your own account name!

## Overview of your architecture

You currently have an AWS root account, managing your domain name, and an AWS account for your dev environment.

I want my production front-end to be exposed on **app._my-domain.org_** and my production back-end on **api._my-domain.org_**. Feel free to change those, but I strongly recommend you keep the same pattern for all your environments. As your product grows, you will probably end up needing a DevOps engineer helping you automate everything, and consistency in this case is very important to help them take over the project. Once they have joined and automated this process, running this entire tutorial will only take a few seconds.

So my rule is the following one: my application subdomain (`dev-app`, `app` etc) is the same as my AWS account alias suffix and as my email address prefix. That means my DevOps engineer will only need to configure one parameter, and everything else will be the same across my different environments.

The different accounts I want to create are the following ones: 

| environment    | AWS account alias    | account email address          | front-end                | back-end                 | My colour | 
|----------------|----------------------|--------------------------------|--------------------------|--------------------------|-----------|
| _root account_ | _my-domain_          | admin@_my-domain.org_          | N/A                      | N/A                      | N/A       |
| production     | _my-domain_-app      | app.admin@_my-domain.org_      | app._my-domain.org_      | api._my-domain.org_      | Red       |
| test           | _my-domain_-test-app | test-app.admin@_my-domain.org_ | test-app._my-domain.org_ | test-api._my-domain.org_ | Green     |
| dev            | _my-domain_-dev-app  | dev-app.admin@_my-domain.org_  | dev-app._my-domain.org_  | dev-api._my-domain.org_  | Blue      |

## Prepare the front-end
### Create a subdomain for the environment

We want our domain to be hosted in our environment account. So let's create a new hosted zone for the dev environment.

#### Create a subdomain

1. Make sure you are logged in to your environment account:
    - At the top-right corner of your console, if you are in **_my-domain_-dev-app**, all good.
    - Otherwise, (assuming you set up your environment following [[this tutorial|Create a (sub) account in AWS]]) at the top-right corner of your console, click **<YOUR_USERNAME>** > **Role history** > **_my-domain_-dev-app** or **<YOUR_USERNAME>** > **Switch role** > `my-domain-dev-app` + `admins` + `my-domain-dev-app` + Blue.
2. In the search bar at the top of your console, go to [**Route 53**](https://console.aws.amazon.com/route53) and make sure you are in the **Dashboard**.
3. Then create a new hosted zone by clicking the **[Create hosted zone]** button:
    - **Domain name**: **dev-app._my-domain.org_**.
    - **Description**: "**Frontend domain for the dev-app application.**".
    - Make sure it is a **Public hosted zone**.
4. Then click the **[Create hosted zone]** button.

You now have 2 DNS records:
- A NS record with the servers where your subdomain is handled.
- A SOA record describing your subdomain.

But we have an issue here. The master account manages the main domain. So we need to make sure it knows where to look for when there is a call to this specific subdomain.

#### Get your main domain to know where to manage your subdomain

5. Copy the 4 servers from the NS record you just created. They should look like "**ns-XXX.awsdns-YY.ZZZ.**". Let's assume you have the 4 following servers:
    ```
    ns-111.awsdns-11.com.
    ns-222.awsdns-22.org.
    ns-333.awsdns-33.co.uk.
    ns-444.awsdns-44.net.
    ```
6. Go back to your main account: Click on **_my-domain_-dev-app** on the top-right corner of your console > **Back to <YOUR_USERNAME>**
7. Go to [**Route 53**](https://console.aws.amazon.com/route53), in your [**Hosted zones**](https://console.aws.amazon.com/route53/v2/hostedzones#) and open your hosted zone **_my-domain.org_**.
8. Click the **[Create record]** button.
9. Create a new NS record with the DNS servers you just copied from the environment account:
    - **Record name**: **dev-app._my-domain.org_**.
    - **Record type**: **NS - Name servers for a hosted zone**.
    - **Value**: The 4 server names you copied from your environment account (the example was): 
        ```
        ns-111.awsdns-11.com.
        ns-222.awsdns-22.org.
        ns-333.awsdns-33.co.uk.
        ns-444.awsdns-44.net.
        ```
10. Click **[Create record]** to create the record.

Your frontend subdomain is now accessible.

### Create an S3 bucket

The S3 bucket is where our website/SPA will be hosted. Its name has to be unique across all the AWS accounts. Your S3 bucket name will include the environment identifier **dev-app**.
1. Let's go back to your environment account (now, you know the way: **<YOUR_USERNAME>** > **Role history** > **_my-domain_-dev-app**).
2. In the main search bar, go to [**S3**](https://s3.console.aws.amazon.com/s3/).
3. Create a bucket by clicking the button **[Create bucket]**
    - **Bucket name**: **static.dev-app._my-domain.org_**. Please note this value can be whatever you want. As long as (1) it is unique across all your environments (2) you know this is the bucket that hosts your SPA!
    - **AWS Region**: This is the region of the world where your data will be stored. It is preferable to pick a region close to your customers. I personally want my data to be in Europe, and Ireland tends to have services with cheaper prices than other European regions. I am going to pick Ireland.
    - In the section **Block Public Access settings for this bucket**, untick all so the bucket becomes public. You will have a warning message. Do not worry about it: just **acknowledge it might become public**. You will want your customers to access your website/SPA anyway.
4. Click **[Create bucket]**.

Now that your bucket is created and ready to host your website, you want to make sure your customers (as in anyone) can read it. We will also make sure only users from the account we are populating can update its content (such as your CICD user for example):

5. Start by extracting your dev-app account ID: On the top-right of your console, click on your environment role _my-domain-dev-app_ and **copy your account ID**. It is a 12-digit number under the **Account:** label. Let's assume the value you found is `111111111111`.
6. Open your bucket and go to the **Permissions** tab.
7. Scroll down to **Bucket policy**, and click **[Edit]**. Then write the following policy (do not forget to update the resource ARN with your bucket's ARN suffixed with "/*"):
    ```json
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "Allow-anyone-to-read",
                "Effect": "Allow",
                "Principal": {
                    "AWS": "*"
                },
                 "Action": "s3:GetObject",
                "Resource": "arn:aws:s3:::static.dev-app.my-domain.org/*"
            },
            {
                "Sid": "Allow-our-users-to-edit",
                "Effect": "Allow",
                "Principal": "*",
                "Action":  [
                    "s3:ReplicateObject",
                    "s3:PutObject",
                    "s3:AbortMultipartUpload",
                    "s3:DeleteObjectVersion",
                    "s3:DeleteObject",
                    "s3:ReplicateDelete"
                ],
                "Resource": "arn:aws:s3:::static.dev-app.my-domain.org/*",
                "Condition": {
                    "StringEquals": {
                        "aws:PrincipalAccount": "111111111111"
                    }
                }
            }
        ]
    }
    ```
8. Then save the changes.
9. On your local machine, create the file `index.html` with the following content:
    ```html
    <html>
        <body>
            Welcome to my environment!
        </body>
    </html>
    ```
10. Upload the file at the root of the bucket (**Objects** tab > **[Upload]** > **[Add files]** > Select `index.html` > **[Upload]** > **[Close]**).
11. Go to the **Properties** tab of your bucket.
12. Scroll down to **Static website hosting**, click **[Edit]** and then **Enable**:
    - We are creating a **Host a static website**.
    - With the **Index document** being `index.html`.
13. Then save the changes.
14. Go to the **Properties** tab and scroll down to the bottom. You will see the **Bucket website endpoint** looking like `http://static.dev-app.my-domain.org.s3-website-<ACCOUNT_REGION>.amazonaws.com`. Copy this endpoint for the next step.

Your S3 bucket is ready to host your website. At the moment, it only contains a simple HTML page, but do not worry. We are going step by step here, and we will host a real website soon. At the moment, we do not need more to test the architecture works.

If you want to test it, you can currently see your basic web page on the URL `http://static.dev-app.my-domain.org.s3-website-<ACCOUNT_REGION>.amazonaws.com`.

### Create a CloudFront distribution

Cloud Front adds a security layer on top of the URLs you want to expose and speeds up the delivery by allowing you to cache your website. In our case, we are going to use it to make sure our website is exposed via HTTPS. 
1. In your environment account.
2. In your search bar, go to [**CloudFront**](https://console.aws.amazon.com/cloudfront).
3. Click **[Create a distribution]** and **[Get started]**.
4. Start by scrolling down to the **SSL certificate** (for your HTTPS): Click **[Request or import a certificate with ACM]**.
    - You are forwarded to another page asking you details about the certificate you want to create: 
        1. **Domain name**: `*.my-domain.org`, then **[Next]**.
        2. I pick email validation - I find it much easier, then click the **[Next]** button.
        3. Add tags if you want, then click the **[Review]** button.
        4. If you are happy with everything: **[Confirm and request]**.
        5. An email has been sent to **admin@_my-domain.org_** (the owner of `*.my-domain.org`). Just open the email and approve the certificate creation by clicking the link.
        6. You will be forwarded to a page asking you to approve the certificate creation. The certificate will be located in us-east-1, as per all the certificates. 
        7. Go back to your AWS console, and in the certificate creation workflow, click the **[Continue]** button.
5. Once the certificate is created, you might need to reload your page or restart the creation of your CloudFront distribution. If so, just re-get started with a new CloudFront distribution:
    - **Origin Domain Name**: **DO NOT SELECT THE S3 BUCKET**. Here, we want to write the URL of the S3 bucket you read on step 14 of creating a bucket. Just remove the protocol and trailing "/" before pasting it. It should look like **static.dev-app._my-domain.org_.s3-website-<ACCOUNT_REGION>.amazonaws.com**.
    - In section **Default cache behavior**:
        - **Viewer Protocol Policy**: **Redirect HTTP to HTTPS**.
    - **Alternate domain name (CNAME)**: Add item **dev-app._my-domain.org_**.
    - **SSL Certificate**: **Custom SSL Certificate** and in the input field, pick `*.my-domain.org`.
6. Click the **[Create Distribution]** button.

If you go back to [your list of distributions](https://console.aws.amazon.com/cloudfront), you can now see your CloudFront distribution being created. Its status should be "In Progress". It will take a few minutes before it is operational. 

### Expose your CloudFront distribution

Now, let's expose your front-end to the world. Any idea where to do this? Of course! Route 53:
1. In your environment account.
1. In your search bar, go to [**Route 53**](https://console.aws.amazon.com/route53).
1. Open your [hosted zone](https://console.aws.amazon.com/route53/v2/hostedzones#) **dev-app._my-domain.org_**.
1. Click the **[Create record]** button:
    - **Record name**: Leave empty (to dev-app._my-domain.org_).
    - **Record type**: **A – Routes traffic to an IPv4 address and some AWS resources**.
    - **Value**: Toggle the **Alias** button: we need it to be an **Alias to CloudFront distribution** that we just created.
1. Click the **[Create record]** button.

Brilliant! You should now have your web page available on both **http://dev-app._my-domain.org_** and **https://dev-app._my-domain.org_**.

Be aware that your CloudFront distribution will need a bit of time to get deployed, so your website might not be available straight away.

### Prepare CICD user for your frontend

Now our environment is ready to host our SPA, we need a user the CICD pipeline will use to deploy our project. We could create a single user in the master account that has the permission to assume a role in each of our environments, but this is not trivial to implement and I like my CICD flows to be simple. Also, if your credentials get stolen, this would compromise your entire system. I like the idea of having a single user deploying on a single environment. Also, remember that when configuring your S3 bucket, we did make sure only a user from this account would be able to update the content of the bucket.

As we said earlier anyway, once your team grows and you have a DevOps engineer joining, all this will only take a few seconds to run!

Let's create our environment-specific CICD user.

#### Create a policy to deploy the frontend to S3

1. **In your environment account**.
1. Go to **[IAM](https://console.aws.amazon.com/iam)**.
1. Go to the **Policies** tab.
1. We want our user to be able to:
    - Push our SPA to the S3 bucket we just created.
    - Refresh the CloudFront distribution to remove any cache.
1. Create a policy to deploy the frontend to S3:
    1. Click the **[[Create policy]](https://console.aws.amazon.com/iam/home#/policies$new)** button.
    1. In the **JSON** tab, paste the following JSON content (do not forget to change `dev-app` and `my-domain` with the right values):
    ```json
    {
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Action": [
                "s3:ReplicateObject",
                "s3:PutObject",
                "s3:AbortMultipartUpload",
                "s3:DeleteObjectVersion",
                "s3:ListBucket",
                "s3:DeleteObject",
                "s3:ReplicateDelete"
            ],
            "Resource": [
                "arn:aws:s3:::static.dev-app.my-domain.org"
            ]
        }]
    }
    ```
    1. Click **[Next: Tags]**.
    1. Add any tags you want, then click **[Next: Review]**.
    1. Enter your policy description:
        - **Name**: `frontendDeployContent`.
        - **Description**: `Allow deployment of an SPA in the my-domain S3 bucket.`.
    1. Click **[Create policy]**.

#### Create a policy to refresh the CloudFront cache

1. Create a policy to refresh the CloudFront cache:
    1. Go to your **[CloudFront distributions](https://console.aws.amazon.com/cloudfront)**.
    1. **Copy the distribution ID** we need to refresh (the one you created earlier). The ID is a 14-digit ID composed of numbers and capital letters. Let's assume the value you found is `XXXXXXXXXXXXXX`.
    1. On the top-right of your console, click on your environment role _my-domain-dev-app_ and **copy your account ID**. It is a 12-digit number under the **Account:** label. Let's assume the value you found is `111111111111`.
    1. Go back to **[IAM](https://console.aws.amazon.com/iam)**, in the **Policies** tab.
    1. Click the **[[Create policy]](https://console.aws.amazon.com/iam/home#/policies$new)** button.
    1. In the **JSON** tab, paste the following JSON content (do not forget to change `111111111111` and `XXXXXXXXXXXXXX` with the right values):
    ```json
    {
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Action": "cloudfront:CreateInvalidation",
            "Resource": [
                "arn:aws:cloudfront::111111111111:distribution/XXXXXXXXXXXXXX"
            ]
        }]
    }
    ```
    1. Click **[Next: Tags]**.
    1. Add any tags you want, then click **[Next: Review]**.
    1. Enter your policy description:
        - **Name**: `frontendRefreshCache`.
        - **Description**: `Allow refresh of the CloudFront distribution exposing our SPA.`.
    1. Click **[Create policy]**.

Now you have created the permissions your user needs to deploy your SPA, let's create the user itself.

#### Create the CICD user

1. **In your environment account**.
1. Go to **[IAM](https://console.aws.amazon.com/iam)**.
1. Go to the **Users** tab.
1. Click the **Add user** button.
    - **User name**: `cicd_frontend`.
    - **Access type**: **Programmatic access**.
1. Click the **[Next: Permissions]** button.
1. Select **Attach existing policies directly**.
    - Select `frontendDeployContent`.
    - Select `frontendRefreshCache`.
1. Click the **[Next: Tags]** button.
1. Add any tags you want, then click **[Next: Review]**.
1. Click **[Create user]**.

You can now see your `cicd_frontend` user in a table, with its **Access key ID** and its **Secret access key**. Make sure you know how to access these values. You will need them to set up your CICD pipeline.

-----
## What is next?

You now have an environment ready to host a SPA. I would recommend you [[start your own Angular project|Start an Angular project]] to get ready to deploy it in your brand new bucket.

If you want to add extra layers of security, AWS [gives some advice](https://aws.amazon.com/premiumsupport/knowledge-center/cloudfront-serve-static-website/) on other options to expose the content of an S3 bucket via CloudFront, and their Github account offers [a tutorial](https://github.com/aws-samples/amazon-cloudfront-secure-static-site#user-content-amazon-cloudfront-secure-static-website) to create a more complex and more secure architecture.