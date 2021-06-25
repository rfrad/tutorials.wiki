## Who is this tutorial for?

For anyone who has their domain registered with Google but wants to manage it using AWS (Route 53).

## Prerequisite

For this tutorial, you need to own a domain that is **not** yet registered within AWS and you need to have created an AWS account. 

If you need some help getting there, here is a tutorial to [create a Google workspace account and register a domain](/rfrad/project_setup/wiki/Create-Google-workspace-account-and-register-your-domain), and here is another one to [create an AWS account](/rfrad/project_setup/wiki/Create-your-AWS-account).

A notion that could be interesting to know is the concept of [region in AWS](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/#Regions). In a nutshell, it is a geographic region in the world where are located groups of Amazon datacenters. Some services are **Global** (not linked to any region in particular), some others are **region-specific** (running on a specific region).

## What technologies are we going to use?

We are going to use [AWS console](https://aws.amazon.com) and in particular, the service **Route 53** to set up the configuration. Route 53 is the DNS service of AWS. Its name comes from the port 53, which is the port a DNS server listens to. 

We will also have to manipulate [Google domains](https://domains.google.com/registrar) since our domain is currently managed there. 

Once everything is set up, we will use the service **S3** to make sure our domain is properly managed via AWS. S3 is kind of a repository in the cloud where you can store folders and files. In our case, it is particularly interesting because of its ability to also host static websites. To make sure everything is properly set up, we will expose a "hello world" HTML page using S3 and Route 53. 

## What are the costs?

- Maintaining your domain via AWS (Route 53) costs [$0.50/month/domain](https://aws.amazon.com/route53/pricing/).
- S3 costs roughly [$0.03/month/GB stored](https://aws.amazon.com/s3/pricing/).

-----

# Play time now!

In this tutorial, I am showing how I registered the domain _my-domain.org_. Without stating the obvious here: please replace each occurrence of "_my-domain.org_" with your own domain name!

Before starting, I'm going to give back the credit to the one it belongs: most of this tutorial has actually be written following [this article](https://medium.com/@limichelle21/connecting-google-domains-to-amazon-s3-d0d9da467650) (in particular steps 4 and 5). So, thank you Michelle!

## Create a hosted zone in AWS

The first step will be to create a hosted zone in AWS. 

1. Log in to your [AWS Console](https://aws.amazon.com) and in the main menu, look for the service [**Route 53**](https://console.aws.amazon.com/route53).
2. If you are on the **Route 53 Dashboard** section, under **DNS management**, click [Create hosted zone]. If you are on the **Hosted zones** section, click one of the [Create hosted zone] buttons.
3. In the **Domain name** field, enter your domain name (_my-domain.org_) and make sure it is a **Public hosted zone**. Please note that the domain name here is the domain as you purchased it. **Do not use a subdomain** (ie ~_www.my-domain.org_~ or ~_app.my-domain.org_~) - we will have plenty of time to do that later. 
4. Then click **[Create hosted zone]**.

At this stage, 2 DNS records have been created: 
- An SOA record (giving general information about your domain).
- An NS record (indicating which servers contains the actual records) which value is composed of 4 domain names looking like _ns-XXX.awsdns-YY.zzz_.

Now, we need to add an MX record for the email:
 - An MX record lists the servers used for the emails of this domain. 

This third record will basically let you use the email address you created earlier after the transfer is done to AWS. 

5. Create a new record by clicking **[Create record]**:
    - Leave Record name empty
    - Set **Record type** to **MX - Specifies mail servers**
    - Set the **Value** with [the values provided by Google](https://support.google.com/a/answer/140034?hl=en):
    ```
        1 ASPMX.L.GOOGLE.COM
        5 ALT1.ASPMX.L.GOOGLE.COM
        5 ALT2.ASPMX.L.GOOGLE.COM
        10 ALT3.ASPMX.L.GOOGLE.COM
        10 ALT4.ASPMX.L.GOOGLE.COM
    ```
6. Then save your record by clicking **[Create record]**.

Feel free to check [Cloudfare](https://www.cloudflare.com/en-gb/learning/dns/dns-records/) if you want to learn more about DNS records in general.

For now, we are interested in the NS record we created on step 4. We will need to copy/paste these 4 domains in Google domains, so make sure you know how to find them back.

## Let Google domains know about the changes

Now, we need to let Google know that the DNS is not managed on their servers anymore.

1. Go to ([Google domains](https://domains.google.com/registrar/)).
2. Click on the **Manage** link next to _my-domain.org_.
3. From the menu, click **DNS** and scroll down to the **Name servers** section. 
4. Select the **Use custom name servers** option.
5. Now add the 4 DNS servers, one by one in the **Name server** fields (you will need to add 3 new fields by pressing the [**+**] button). Please note that the final "." (suffixing each of the 4 domains in Route 53) is not needed when filling up the records.
6. You can now press [Save]. You might have a warning message about turning off DNSSEC. In this series of tutorials, we have just created our domain, so this can be ignored. 

## Test Route 53

Let's create a small static website to test all this. Please note this is not the recommended way to expose a website. This is just a quick test to make sure everything is in place. 

You will see that the S3 bucket we are going to create has the same name as per the Route 53 record accessing it. This has to be the case to make sure the mapping is successful. 

### Create an S3 bucket

1. Log in to your [AWS Console](https://aws.amazon.com) and in the main menu, look for the service [**S3**](https://s3.console.aws.amazon.com/s3).
2. An S3 bucket is a bit like a folder in the cloud. We are going to create one by clicking the button **[Create bucket]**.
3. Name your bucket **test._my-domain.org_**. 
4. Before choosing the **AWS Region** it is interesting to know that an S3 bucket name is **Global**. Hence you cannot reuse a bucket name, even in another account. The region here only defines where the data is going to be stored. I am going to pick Ireland. I want my website to be hosted in Europe, and to be fair, there are multiple services where costs in Ireland are cheaper than in London or Frankfort. 
5. Then scroll down to **Block all public access** and untick all of them. We do not want any security on this bucket.
6. You can then click **[Create bucket]**
7. Once the bucket is created, we are going to make it public to anyone. Open your bucket **test._my-domain.org_** and go to the **Permissions** tab.
8. Now, edit the **Bucket policy** and paste the following code (do not forget to update your domain name, line 8):
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::test.my-domain.org/*"
        }
    ]
}
```

Your S3 bucket is now created. 

### Define your S3 bucket as a static website

1. Create a file on your local machine called `index.html` with the following content:

```
<html>
    <body>
        Welcome to test.my-domain.org!
    </body>
</html>
```
2. Open your bucket **test._my-domain.org_** and go to the **Objects** tab.
3. Upload the `index.html` file at the root of the bucket. You can drag and drop the file in the console.
4. Open your bucket **test._my-domain.org_** and go to the **Properties** tab.
5. Scroll down to the **Static website hosting** section, **Edit**, and **enable** Static website hosting. Make sure you **Host a static website** and define **Index document** as `index.html` (this is the name of the file we have just uploaded).
6. **Save changes**

### Expose your website using Route 53

1. In the AWS main menu, look for the service [**Route 53**](https://console.aws.amazon.com/route53).
2. Open your [Hosted zones](https://console.aws.amazon.com/route53/v2/hostedzones#) and open _my-domain.org_.
3. Create a new record by clicking the button **[Create record]** and configure the record with:
    - **Record name**: "test._my-domain.org_".
    - **Record type**: **A** (this is an alias to the S3 bucket).
    - **Value** is an **Alias** (toggle the Alias button). It is an **Alias to S3 website endpoint**, in the region you picked when creating your S3 bucket. Select the S3 bucket we just created: "test._my-domain.org_".
4. Create the record.

### Make sure everything is setup

- You can now go to your browser and load the page **http://test._my-domain.org_/**. Brilliant! Your domain is managed by AWS!
- You can still receive emails on admin@_my-domain.org_. Congrats! Google can still have access to the domain for the emails!

### Clean up

Now you know everything is set up properly, you can **delete the test._my-domain.org_ Route 53 record** and the **test._my-domain.org_ S3 bucket**.

-----

## What is next?

Your AWS account can now manage your domain. The next step for your SaaS project is to create a new environment in AWS. For doing so, we are going to [create specific AWS account for this environment](/rfrad/project_setup/wiki/Create-a-(sub)-account-in-AWS) for our dev environment. You will have to reproduce this step for each environment you want to create.