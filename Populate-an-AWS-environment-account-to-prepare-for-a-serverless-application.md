## Who is this tutorial for?

This tutorial is for anyone who wants their AWS account to be "deployment-ready". It assumes you are deploying a serverless backend and a SPA frontend in S3.

## Prerequisite

You will need to have created a specific account for one of your environments. This tutorial is actually the next step, right after [creating an AWS account for an environment](/rfrad/project_setup/wiki/Create-a-(sub)-account-in-AWS/).

A notion that could be interesting to know is the concept of [region in AWS](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/#Regions). In a nutshell, it is a geographic region in the world where are located groups of Amazon datacenters. Some services are Global (not linked to any region in particular), some others are region-specific (running on a specific region).

## What technologies are we going to use?

The AWS console. We will manipulate quite a few services in there, including (but not limited to!):
- S3: to store the SPA.
- Route 53: to register the environment name.
- CloudFront: to expose the SPA.
- IAM: to create a user for the CICD.

## What are the costs?

For each new environment account we configure:
- We will create a subdomain for the account. Maintaining this subdomain via AWS (Route 53) costs [$0.50/month/domain](https://aws.amazon.com/route53/pricing/).
- We will create a CloudFront distribution. You can check the pricing [here](https://aws.amazon.com/cloudfront/pricing/), but in my experience, it costs less than $1/month.
- We will host our website in S3. If your data is stored in Ireland, the cost is lower than $0.03/GB/month.

-----
# Play time now!

In this tutorial, I am showing how to populate the account used for a development environment. I will use the account alias _my-domain-dev-app_. Without stating the obvious here: please replace each occurrence of "_my-domain_" with your own account name!

## Overview of your architecture

You currently have an AWS root account, managing your domain name, and an AWS account for your dev environment.

I want my production front-end to be exposed on **app._my-domain.org_** and my production back-end on **api._my-domain.org_**. Feel free to change those, but I strongly recommend you keep the same pattern for all your environments. As your product grows, you will probably end up needing a DevOps engineer helping you automate everything, and consistency in this case is very important to help them take over the project. Once they have joined and automated this process, running this entire tutorial will only take a few seconds.

The different accounts I want to create are the following ones: 

| environment    | AWS account alias    | account email address          | front-end                | back-end                 |
|----------------|----------------------|--------------------------------|--------------------------|--------------------------|
| _root account_ | _my-domain_          | admin@_my-domain.org_          | N/A                      | N/A                      |
| production     | _my-domain_-app      | app.admin@_my-domain.org_      | app._my-domain.org_      | api._my-domain.org_      |
| test           | _my-domain_-test-app | test-app.admin@_my-domain.org_ | test-app._my-domain.org_ | test-api._my-domain.org_ |
| dev            | _my-domain_-dev-app  | dev-app.admin@_my-domain.org_  | dev-app._my-domain.org_  | dev-api._my-domain.org_  |

## Prepare the front-end
### Create a subdomain for the environment

We want our domain to be hosted in our environment account. So let's create a new hosted zone for the dev environment.

1. Make sure you are logged in to your environment account:
    - At the top-right corner of your console, if you are in **_my-domain_-dev-app**, all good.
    - Otherwise, at the top-right corner of your console, click **<YOUR_USERNAME>** > **Role history** > **_my-domain_-dev-app** or **<YOUR_USERNAME>** > **Switch role** > `my-domain-dev-app` + `admin` + `my-domain-dev-app` + Blue.
2. In the search bar at the top of your console, go to [**Route 53**](https://console.aws.amazon.com/route53) and make sure you are in the **Dashboard**.
3. Then create a new hosted zone by clicking the **[Create hosted zone]** button:
    - **Domain name**: **dev-app._my-domain.org_**.
    - **Description**: **Frontend domain for the dev-app application.**.
    - Make sure it is a **Public hosted zone**.
4. The click the **[Create hosted zone]** button.

You now have 2 DNS records:
- A NS record with the servers where your subdomain is handled.
- A SOA record describing your subdomain.

But we have an issue here. The master account manages the main domain. So we need to make sure it knows where to look for when there is a call to this specific subdomain:

5. Copy the 4 servers from the NS record we just created. They should look like **ns-XXX.awsdns-YY.ZZZ.**. Let's assume you have the 4 following servers:
    ```
    ns-111.awsdns-11.com.
    ns-222.awsdns-22.org.
    ns-333.awsdns-33.co.uk.
    ns-444.awsdns-44.net.
    ```
6. Go back to your main account: Click on **_my-domain_-dev-app** on the top-right corner of your console > **Back to <YOUR_USERNAME>**
7. Go to [**Route 53**](https://console.aws.amazon.com/route53) in your main account and open your hosted zone **_my-domain.org_**.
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
2. In the main search bar, go to [S3](https://s3.console.aws.amazon.com/s3/).
3. Create a bucket by clicking the button **[Create bucket]**
    - **Bucket name**: **static.dev-app._my-domain.org_**.
    - **AWS Region**: This is the region of the world where your data will be stored. It is preferable to pick a region close to your customers. I personally want my data to be in Europe, and Ireland tends to have services with cheaper places than other European regions. I am going to pick Ireland.
    - In the section **Block Public Access settings for this bucket**, untick all so the bucket becomes public. You will have a warning message. Do not worry about it: just acknowledge it might become public. You will want your customers to access your website/SPA anyway.
4. Click **[Create bucket]**.

Now that your bucket is created and ready to host your website, you want to make sure your customers can read it.

5. Open your bucket and go to the **Permissions** tab.
6. Scroll down to **Bucket policy**, and click **[Edit]**:
    ```
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "AWS": "*"
          },
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::static.dev-app.my-domain.org/*"
        }
      ]
    }
    ```
7. Then save the changes.
8. On your local machine, create the file `index.html` with the following content:
    ```
    <html>
        <body>
            Welcome to my environment!
        </body>
    </html>
    ```
9. Upload the file at the root of the bucket.
10. Go to the **Properties** tab of your bucket.
11. Scroll down to **Static website hosting**, click **[Edit]** and the **Enable**:
    - We are creating a **Host a static website**.
    - With the **Index document** being `index.html`.
12. Then save the changes.

Your S3 bucket is ready to host your website. At the moment, it only contains a simple HTML page, but do not worry. We are going step by step here, and we will host a real website soon. At the moment, we do not need more to test the architecture works.

### Create a CloudFront distribution

Cloud Front 
### 
## Prepare the back-end
### Create a subdomain for the environment
1. env dev -> create new hosted zone dev-api._my-domain.org_
2. Replicate NS from dev to master
## Prepare the CI/CD user

-----
## What is next?

/// You are now here ///. /// Next step is to go there ///.