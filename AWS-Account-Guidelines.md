### Purpose

Define a standard: When to use different AWS accounts to separate environments {Production, Stage & Dev} versus using IAM users, groups and roles to secure resources within a single account.  A hybrid approach {Production vs. Non-Production} is also another option to consider.

### Factors

Some important factors to consider...

<ol>
<li>IAM Resource Level Permissions
<li>Tagging
<li>CloudTrail
<li>Third Party Applications
</ol>

### IAM Resource Level Permissions

Resource-level permissions allow you to specify individual resources (ARNs) within an IAM policy.  Not all AWS services support resource-level permissions. Some notable services that currently do not support resource-level permissions include:

<ul>
<li> Auto Scaling
<li> Amazon ElastiCache
<li> Amazon CloudWatch
<li> AWS Config
<li> AWS Billing and Cost Management
</ul>

Action-level permissions...

### Tagging
