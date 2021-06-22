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
2. In the main menu bar, look for the **IAM** service.
3. Go to **User groups** menu and click the [Create group] button.
4. The group name is going to be **superadmins**. This is a group of users that will have access to pretty much everything.
5. We do not have any users yet, so let's jump to the "Attach permissions policies" section
6. In the **Attach permissions policies** section, select the policies **AdministratorAccess** and **Billing**. We might want to add extra policies later on, but at the moment, they are the 2 main ones.
7. Then press [Create group]

If you open the created group and go to the permissions section, both **Billing** and **AdministratorAccess** should be listed.

## Create admin user (for you!)

1. In IAM, go to **Users** menu and click [Add user].
2. Give your user a name. This is going to be their/your login.
3. In terms of access, **Programmatic access** would typically be given to a tools that will call AWS APIs (like a CICD tool for example) or to a developer. **AWS Management Console access** is for a UI access; what we are doing right now. I want my user to have both. Just pick what is best for you.
4. Set your password security requirements and continue.
5. Select the group **superadmins** (or any others you have created if you prefer).
6. You can add tags if you want. But to b honest, my AWS knowledge is not deep enough to explain the value of them.
7. Review and [Create user]

## Login using your new user

You can now either log out or open a new browser and login with your new user.

1. Go to [AWS console](https://aws.amazon.com/), **My Account** > **AWS Management Console**
2. Select **IAM user**
3. Enter your account ID. This is the account name you used when you created it (if you followed [this tutorial](/rfrad/project_setup/wiki/Create-your-AWS-account#create-account), it is the domain name you used instead of "petitgouter")
