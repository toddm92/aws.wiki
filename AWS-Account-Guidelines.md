### Purpose

Define an AWS account standard.

### Options

Use different AWS accounts to separate environments {Production, Stage & Dev} versus using IAM users, groups and roles to secure resources within a single account.  A hybrid approach {Production & Non-Production} is also an option.

### Factors

Important factors and limitations to consider.

<ol>
<li>IAM Resource Level Permissions
<li>Using Tags
<li>CloudTrail
<li>Third Party Applications
</ol>

### IAM Resource Level Permissions

Resource-level permissions allow you to specify individual **resources** (ARNs) within a service in an IAM policy.  Resource-level policies allow for more granularity versus action-level only polices.  Not all AWS services support resource-level permissions however. Some notable services that currently do not support resource-level permissions include:

<ul>
<li> Auto Scaling
<li> Amazon ElastiCache
<li> Amazon CloudWatch
<li> AWS Config
<li> AWS Billing and Cost Management
</ul>

Action-level permissions specify individual **actions** for a service in an IAM policy.  IAM users have the same privileges for all the resources for that service.

**Examples**

This action-level policy permits CloudWatch read-only log access.  IAM users assigned this policy will have read-only access to all CloudWatch log resources.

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

A resource-level policy provides more granularity.  An IAM user assigned this policy will have full access to the service Route 53, but will not be allowed to make changes to specific resources (ARNs).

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

Tags are a great way to organize your AWS resources and view billing reports.  You can tag most all AWS resources.  Elastic IPs and Key Pairs are two notable resources that currently don't support tags.  To secure your resources using tags, you could tag all your production EC2 instances with the key value "Prod", for example.  Then define your permissions in an IAM group to make sure only a subset of users have permissions to resources in the production environment.

Example

The following policy explicitly denies a user the ability to manage a critical "Prod" instances.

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

If you decide to use tags as a basis for setting permissions on instances you'll need to restrict which users have permissions to apply, remove and modify tags.  This means restricting users that have permissions to use the ec2:CreateTags and ec2:DeleteTags actions.
