<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Cloud Security with AWS IAM

**Project Link:** [View Project](http://nextwork.ai/projects/aws-security-iam)

**Author:** Duyugan, Aniewent Sharbel  
**Email:** aniewents@gmail.com

---

![Image](http://nextwork.ai/appreciative_cyan_serene_hamster/uploads/aws-security-iam_1c864649)

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate the basics of cloud security by using AWS IAM to configure and manage account permissions.I'm doing this project to learn the exact skills used by specialized IAM engineers to protect company data.

### Tools and concepts

Services I used were Amazon EC2 and AWS IAM. Key concepts I learnt include creating IAM users, configuring permission policies, managing user groups, and setting up account aliases. I also learned how to use the Policy Simulator, how JSON policies work, how to launch and tag an EC2 instance, and how to log in as another IAM user to test access.

### Project reflection

This project took me approximately 1 hour and 30 minutes. The most challenging part was understanding the IAM policy, especially since it contained multiple complex statements. It was most rewarding to see the permission explicitly denied when our intern tried to delete our production instance—it proved that our IAM access management worked perfectly!

---

## Tags

### What I did in this step

In this step, I will lauch two Amazon EC2 instances because we need this extra compute capacity to handle the spike in web traffic and users.

### Understanding tags

Tags are labels attached to cloud resources. They make it easier to group related assets, allocate and track costs, and enforce security or operational policies across multiple resources simultaneously.

### My tag configuration

The tag I’ve used on my EC2 instances is called Env, which stands for Environment. The value I’ve assigned for my instances are production and development.

![Image](http://nextwork.ai/appreciative_cyan_serene_hamster/uploads/aws-security-iam_2e0e5a5d)

---

## IAM Policies

### What I did in this step

In this step, I will use IAM policies to configure a new NextWork intern's access because they only need permission to work on the development instance and must be kept out of the production environment.

### Understanding IAM policies

IAM policies are the rules that dictate what actions users can perform inside our AWS account.

### The policy I set up

For this project, I’ve set up a policy using JSON.

### Policy effect

I’ve created a policy that gives the intern full administrative control over any instance labeled with the "development" tag. While they can view details for all other instances, they are explicitly restricted from creating or deleting tags on any resource.

### Understanding Effect, Action, and Resource

The Effect, Action, and Resource attributes of a JSON policy means whether the policy allows or denies the request, the specific operations the user can perform, and the exact AWS assets those permissions apply to.

---

## My JSON Policy

![Image](http://nextwork.ai/appreciative_cyan_serene_hamster/uploads/aws-security-iam_1c864649)

---

## Account Alias

### What I did in this step

In this step, I will set up an Account Aliasbecause this custom login nickname makes it much easier and more straightforward for users to sign in to our AWS console.

### Understanding account aliases

An account alias is a custom nickname for an AWS account, allowing you to use a simple, memorable name instead of a long, complex account ID.

### Setting up my account alias

Creating an account alias took me less than a minute. Now, my new AWS console sign-in URL is using this nickname instead of the standard account ID.

![Image](http://nextwork.ai/appreciative_cyan_serene_hamster/uploads/aws-security-iam_0eb4439b)

---

## IAM Users and User Groups

### What I did in this step

In this step, I will set up two IAM resources—specifically IAM users and IAM user groups—because IAM users provide individual login credentials for people requiring account access, while user groups act as organizational folders that let us easily manage permissions for multiple users who need the exact same level of access.

### Understanding user groups

IAM user groups are like folders for clustering users, allowing you to manage and assign permissions collectively at the group level instead of configuring them individually.

### Attaching policies to user groups

I attached the policy I created to this user group, which means any user we add to this group will automatically inherit the permissions defined in our NextWorkDevEnvironmentPolicy IAM policy.

### Understanding IAM users

IAM users are the specific individuals configured to access and authenticate into our AWS account.

---

## Logging in as an IAM User

### Sharing sign-in details

The first way is to email the login instructions directly to the user, while the alternative is to download a .csv file containing their sign-in credentials.

### Observations from the IAM user dashboard

Once I logged in as my IAM user, I noticed that the user is already denied access to panels on the main AWS console dashboard. This was because I only configured permissions specifically for our development EC2 instance, so the intern doesn't have authorization to view any other services or dashboard components.

![Image](http://nextwork.ai/appreciative_cyan_serene_hamster/uploads/aws-security-iam_6f2ab446)

---

## Testing IAM Policies

### What I did in this step

In this step, I will sign in to the AWS console using the intern's credentials and test access to both the development and production instances because I need to verify that the intern is restricted from making any changes that could impact our production environment

### Testing policy actions

I tested my JSON IAM policy by trying to shut down both the development and production instances.

### Stopping the production instance

When I tried to stop the production instance, I was immediately blocked by an error. This was because the server carries a 'production' tag, which sits completely outside the scope of my IAM policy since interns are only authorized to modify development instances.

![Image](http://nextwork.ai/appreciative_cyan_serene_hamster/uploads/aws-security-iam_0e7a9d6a)

### Stopping the development instance

Next, when I tried to stop the development instance, I successfully saw the instance state change to Stopping and then Stopped. This was because my permission policy explicitly allows the intern (meaning any user assigned to the next-dev-group) to stop instances.

![Image](http://nextwork.ai/appreciative_cyan_serene_hamster/uploads/aws-security-iam_1811801c)

---

## IAM Policy Simulator

To extend my project, I'm going to test our permission policies in a safer, more controlled environment by using the IAM Policy Simulator. I'm doing this because manually shutting down real servers and repeatedly switching between different AWS accounts is highly disruptive and inefficient.

### Understanding the IAM Policy Simulator

The IAM Policy Simulator is an online testing environment where you can select specific users, groups, or roles and see exactly how they would respond to different API calls. It's useful for safely verifying your security policies in seconds without touching any of your live cloud resources.

### How I used the simulator

I set up a simulation for whether our dev user group has permission to StopInstances or DeleteTags. The results were denied for both. I had to adjust the scope of the EC2 instances to ones that are tagged with "development", and once we applied that tag, the permission was successfully allowed.

![Image](http://nextwork.ai/appreciative_cyan_serene_hamster/uploads/aws-security-iam_069d8a621)

---

---
