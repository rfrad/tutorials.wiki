## Who is this tutorial for?

For anyone who ...

## Prerequisite

For this tutorial, you already need to have set up your AWS environment with a CloudFront distribution and an S3 bucket. If you need help doing so, you can check [[this tutorial|Populate an AWS environment account to prepare for a SPA deployment]]. You will also need to have a SPA project up and running [[this tutorial|Start an Angular project]] will help you create an Angular application from scratch.

## What technologies are we going to use?

We are going to use ...

## What are the costs?

- ...
- ...

-----
# Play time now!

In this tutorial, I am showing how /// do something with /// the domain _my-domain.org_. Without stating the obvious here: please replace each occurrence of "_my-domain.org_" with your own domain name!

## Get started

The very first step is to define your workflow. Here is the one I will create here:
```
                CICD pipeline for app.my-domain.org
A: Action
T: Trigger

                       ---------------------
                       | T: push on master |
                       ---------------------
                                 |
                                 V
                       ---------------------
                       | A: Unit tests     |
                       ---------------------
                                 |
                                 V
          -----------------------------------------------
          |                      |                      |
          V                      V                      V
---------------------  ---------------------  ---------------------
| A: Build dev-app  |  | A: Build test-app |  | A: Build app      |
---------------------  ---------------------  ---------------------
          |                      |                      |          
          V                      V                      V          
---------------------  ---------------------  ---------------------
| A: Deploy to      |  | T: Manual         |  | T: Manual         |
|    dev-app        |  ---------------------  ---------------------
---------------------            |                      |          
                                 V                      V          
                       ---------------------  ---------------------
                       | A: Deploy to      |  | A: Deploy to      |
                       |    test-app       |  |    app            |
                       ---------------------  ---------------------

```
## Step 2
## Step 3

-----
## What is next?

/// You are now here ///. /// Next step is to go there ///.