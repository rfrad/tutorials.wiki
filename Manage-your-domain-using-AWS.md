IN PROGRESS

# Who is this tutorial for?

For anyone who has their domain registered with an external provider but wants to manage it using AWS (Route 53).

# Prerequisite

For this tutorial, you need to own a domain that is **not** yet registered within AWS and you need to have created an AWS account. 

If you need some help getting there, here is a tutorial to [create a Google workspace account and register a domain](/rfrad/project_setup/wiki/Create-Google-workspace-account-and-register-your-domain), and here is another one to [create an AWS account](/rfrad/project_setup/wiki/Create-your-AWS-account)

# What technologies are we going to use?

We are going to are going to use [AWS console](https://aws.amazon.com), and in particular the amazon service **Route 53** to setup the configuration. Route 53 is the DNS service of AWS. Its name comes from the port 53, which is the port a DNS server listens to. 

We will also use the amazon service **S3** to make sure our domain is properly managed via AWS. S3 is kind of a repository in the cloud where you can store folders and files. It also allows you to store a static website and more.

# What are the costs?

- Maintaining your domain via AWS (Route 53) costs [$0.50/month/domain](https://aws.amazon.com/route53/pricing/).
- S3 costs roughly [$0.03/month/GB stored](https://aws.amazon.com/s3/pricing/)

# Play time now!

In this tutorial, I am showing how I registered the domain _my-domain.org_. Without stating the obvious here: please replace each occurrence of "_my-domain.org_" by your own domain name!

Most of this tutorial has actually be written following [this article](https://www.entechlog.com/blog/aws/connect-google-domain-to-aws-route-53/).

## Extract domain details

This step is provided for someone who registered their domain using Google. The steps should be very similar for any competitors though.

1. Go to your domain manager ([here it is for Google](https://domains.google.com/registrar/))
2. Click on the **Manage** link next to _my-domain.org_
3. From the menu, click **DNS** and scroll down to the **Name servers** section. Copy the 4 servers that look like _xxxxx.googledomains.com_.

## Create the hosted zone in AWS <= Actually, this does not seem quite right

1. Login to your [AWS Console](https://aws.amazon.com] and in the main menu, look for the service **Route 53**.
2. In the Route 53 dashboard, under **DNS management**, click [Create hosted zone].
3. In **Domain name**, write your domain (_my-domain.org_), and select **Public hosted zone**. 
4. Then [Create hosted zone].

You now have an NS record and a SOA record created.

5. Select the NS record and click the **Edit record** button
6. Scroll down to the value of the record (4 servers that look like _xxx.awsdns-yy.z_)
7. Replace the value by the 4 records extracted from Google domains. Note you need to suffix each record with a ".":
`xxxxx1.googledomains.com.
xxxxx2.googledomains.com.
xxxxx3.googledomains.com.
xxxxx4.googledomains.com.`

----------
# TODO
----------

## Register domain in Route 53



----------
# TODO
----------

