### Purpose

Define an AWS account standard.

### Options

Assuming three distinct environments; Production, Stage and Development

<ol>
<li>Use a different AWS account to separate each environment (Clear separation)
<li>Create a single AWS account for Production and a second to host Stage & Dev (Hybrid solution)
<li>A single account combining all three environments
</ol>

Using different accounts (clear separation) creates strong separation between all resources in each account. This approach can also present a challenge.  For example, you need to re-create IAM users, groups, and policies under each account in order to manage user permissions.  This issue can be somewhat mitigated however, by using federated access.

Combining environments into a single account whether it be all three environments, or the hybrid solution, simplifies the task of managing users and permissions.  It uses IAM users, groups and roles to secure resources within the account.

### IAM Policies

IAM factors and limitations to consider.

<ul>
<li>IAM Resource and Action Level Permissions
<li>Tagging EC2 Resources
</ul>

### IAM Resource and Action Level Permissions

Resource-level permissions allow you to specify individual **resources** (ARNs) for a service in an IAM policy.  Resource-level policies provide more granularity versus action-level only polices.  Not all AWS services support resource-level permissions.

Some notable services that are not currently supported include:

<ul>
<li> Auto Scaling
<li> Amazon ElastiCache
<li> Amazon CloudWatch
<li> AWS Config
<li> AWS Billing and Cost Management
</ul>

Action-level permissions specify individual **actions** for a service in an IAM policy.  Users have the same privileges for all the resources of that service.

**Examples**

This action-level policy permits CloudWatch read-only log access.  IAM users assigned this policy will have read-only access to _all_ CloudWatch logs.

<pre>
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Action" : [
        "logs:Describe*",
        "logs:Get*",
        "logs:TestMetricFilter"
      ],
      "Effect" : "Allow",
      "Resource" : "*"
    }
  ]
}
</pre>

A resource-level policy restricts access to specific ARNs.  An IAM user assigned the policy below will have full access to the Route 53 service, but will not be allowed to make changes to a specific hosted zone.  In this case the resource, _"arn:aws:route53:::hostedzone/ZMYP5IX6PL8YW"_.

<pre>
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Action" : "route53:*",
      "Effect" : "Allow",
      "Resource" : "*"
    },
    {
      "Action" : [
        "route53:ChangeResourceRecordSets",
        "route53:DeleteHostedZone"
      ],
      "Effect" : "Deny",
      "Resource" : "arn:aws:route53:::hostedzone/ZMYP5IX6PL8YW"
    }
  ]
}
</pre>

### Using Tags

Tags are a great way to organize your AWS resources and view billing reports.  You can tag most all AWS resources.  Elastic IPs and Key Pairs are two resources that currently don't support tags.  To secure your resources using tags, you could tag all your production EC2 instances with the Key/Value "Prod", for example.  Then define your permissions in an IAM group to make sure only a subset of users have permissions to resources in the production environment.

**Example**

The following policy explicitly denies a user the ability to manage "Prod" instances.

<pre>
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Action" : [
        "ec2:StartInstances",
        "ec2:StopInstances",	  
        "ec2:RebootInstances",
	"ec2:TerminateInstances"
      ],
      "Condition" : {
        "StringEquals" : {
          "ec2:ResourceTag/Env":"Prod"
        }
      },
      "Resource" : [
        "arn:aws:ec2:us-east-1:xxxx:instance/*"

      ],
      "Effect" : "Deny"
    }
  ]
}
</pre>

Using tags as a basis for setting permissions on instances also has a limitation.  In order to lock down your tags, you'll also need to restrict which users have the ability to create and delete tags.

### CloudTrail

AWS CloudTrail is a service that records a history of API calls for your account and stores that information in a S3 bucket.  Using CloudTrail you can identify changes made to resources in your environment.  Trails are enabled per region for the entire account.  Using a multiple account approach ensures separation of your environments log data.  In a single account, CloudTrail information for all your environments is stored in a single S3 bucket.

### Resources

[AWS Services That Support IAM](http://docs.aws.amazon.com/IAM/latest/UserGuide/Using_SpecificProducts.html)
<br>
[Tagging Your Amazon EC2 Resources](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html)
