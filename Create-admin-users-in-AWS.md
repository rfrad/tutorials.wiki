IN PROGRESS


# Who is this tutorial for?

For anyone who has an AWS account and needs to create an admin role for their users.

# Prerequisite

You need to have created an AWS account. 

# What technologies are we going to use?

You are going to are going to use [AWS console](https://aws.amazon.com), and in particular the amazon service **IAM** to create roles and users.

# What are the costs?

- Using AWS IAM is [free](https://aws.amazon.com/iam/)

# Play time now!

In this tutorial, I am showing how to create an admin role for the account petitgouter. Without stating the obvious here: please replace each occurrence of "petitgouter" by your own organisation name!

## Create admin role

The first step will be to create an admin role within your AWS account. The idea is that you should **never** have to login with the root user to your AWS account. After this tutorial, your personal user will be able to do everything you need within your account.

1. Login to the [AWS console](https://aws.amazon.com/) > **My Account** > **AWS Management Console**.
2. In the main menu bar, look for the **IAM** service
