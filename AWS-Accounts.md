### Purpose

Outline the data needed to help aid in defining an AWS account standard.  The assumption is that we have three distinct environments; Production, Stage and Development.

### AWS Account Options

<ol>
<li>Use a different AWS account to separate each environment.
<li>Create a single AWS account combining all three environments.
<li>Use a single AWS account for Production and a second to host Stage & Dev (a hybrid solution).
</ol>

### Using Different Accounts For Each Environment

Using different accounts creates strong separation between all resources in each account. This approach can also present some challenges.

For example, you need to re-create IAM users, groups, and policies under each account in order to manage user permissions.  This issue can be somewhat mitigated however, by using federated access.

This solution may also present the inconvenience of having to consolidate billing across the three accounts.

### Combining Multiple Environments in a Single Account

Combining environments into a single account whether it be all three environments, or a hybrid solution, simplifies the task of managing users and permissions.  It uses IAM users, groups and roles to secure resources within the account.

Outlined below are a few IAM policy limitations to consider when combining multiple environments into a single account.

<ul>
<li>IAM Resource and Action Level Permissions
<li>Controlling Access to VPC Resources
<li>Using Tags
</ul>

**IAM Resource and Action Level Permissions**

Resource-level permissions allow you to specify individual **resources** (ARNs) for a service in an IAM policy.    Services that support resource-level permissions provide for more granularity versus services limited to action-level permissions. Example:
<pre>
{"Action":"route53:*", "Resource":"arn:aws:route53:::hostedzone/ZMYP5IX6PL8YW"}
</pre>

Action-level permissions specify individual **actions** for a service in an IAM policy.  Users however, have the same privileges for _all_ the resources of that service. Example:
<pre>
{"Action":"logs:*", "Resource":"*"}
</pre>

_Note:_ Not all AWS services support resource-level permissions.  Some notable services that are not currently supported include:

<ul>
<li> Auto Scaling
<li> Amazon ElastiCache
<li> Amazon CloudWatch
<li> AWS Config
<li> AWS Billing and Cost Management
</ul>

**Controlling Access to VPC Resources**

IAM provides security controls for managing EC2 instances in your VPC.  For example, you can establish a policy that permits instances to be launched into a specified VPC/subnet by applying the condition key "ec2:Vpc" to a subnet ARN.

<pre>
...
"Effect": "Allow",
"Action": "ec2:RunInstances",
"Resource": "arn:aws:ec2:us-east-1:xxxxx:subnet/*",
   "Condition": {
    "StringEquals": {
       "ec2:Vpc": "arn:aws:ec2:us-east-1:xxxxx:vpc/vpc-1234abcd"
       }
    }
...
</pre>

Unfortunately, these conditions ("ec2:Vpc" and "ec2:Subnet") are currently not available for the {ec2:StartInstances, ec2:StopInstances, ec2:TerminateInstances and ec2:RebootInstances} actions.  Although not as elegant, tagging your instances, or using one of the other available conditions is still an option.

**Using Tags**

Tags are a great way to organize AWS resources and view billing reports.  You can tag most all AWS resources.  To secure your resources using tags, you could tag all your production EC2 instances with the Value "Prod", for example.  Then define a policy to restrict users from resources in the production environment.

Using tags as a basis for setting permissions on instances however, has a major limitation.  In order to lock down your tags, you also need to restrict which users have the ability to create and delete tags.

### Other Services

**CloudTrail**

AWS CloudTrail is a service that records a history of API calls for your account and stores that information in a S3 bucket.  Using CloudTrail you can identify changes made to resources in your environment.  Trails are enabled per region for the entire account.  Using a multiple account approach ensures separation of your CloudTrail data.  In a single account, CloudTrail information for all your environments is stored together in the same location.  This may be acceptable however, for the Stage and Dev environments.

**Third Party Applications**

How third-party applications access and present your AWS account information is also something consider.

### Resources

[Granting IAM Users Required Permissions for Amazon EC2 Resources](http://docs.aws.amazon.com/AWSEC2/latest/APIReference/ec2-api-permissions.html)
<br>
[AWS Services That Support IAM](http://docs.aws.amazon.com/IAM/latest/UserGuide/Using_SpecificProducts.html)
<br>
[Tagging Your Amazon EC2 Resources](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html)
