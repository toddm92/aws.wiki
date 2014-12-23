**Validate your templates**

Validating your templates will help catch syntax and dependency issues before using them.

<pre>
aws cloudformation validate-template \
 --template-body file://myCFN.template.json
</pre>

***

**Use parameter constraints**

Parameter constraints can help catch invalid values before launching a stack.

<pre><code>
"OwnerService"                  : {
  "Type"                        : "String",
  "Default"                     : "eng",
  "Description"                 : "Owner or service name.",
  "AllowedPattern"              : "[-a-z0-9]*",
  "ConstraintDescription"       : "Must be lowercase, no spaces, dashes ok."
}
</code></pre>

<pre><code>
"BastionCount" : {
  "Type"                        : "Number",
  "Default"                     : "1",
  "MinValue"                    : "0",
  "MaxValue"                    : "1",
  "Description"                 : "Enter '1' to launch a bastion host, or '0' to terminate."
},
</code></pre>

***

**Use AWS-specific parameter types**

The following example will list all the existing key pair names that are available to choose from in the region where you're launching the stack.

<pre><code>
UserKeys" : {
  "Type"                        : "AWS::EC2::KeyPair::KeyName",
  "Description"                 : "Your instance key pair name."
},
</code></pre>

***

**Use NoEcho to hide sensitive data**

Sensitive information such as usernames and passwords will not be displayed.

_**Note:** NoEcho is set to false by default._

<pre><code>
"DBPassword" : {
  "NoEcho"                      : "true",
  "Description"                 : "Master password",
  "Type"                        : "String",
  "MinLength"                   : "8",
  "MaxLength"                   : "16"
}
</code></pre>

***

**Include an Outputs section**

Organize and easily find the information you want. The Outputs section, when used with the Fn::GetAtt intrinsic function, returns the value of one or more attributes.

<pre><code>
"Outputs" : {
  "NatId" : {
  "Description"                 : "NAT Id",
  "Value"                       : { "Ref" : "ec2NATInstance" }
  },
  "NatIP" : {
  "Description"                 : "NAT Public IP",
  "Value"                       : { "Fn::GetAtt" : [ "ec2NATInstance", "PublicIp" ] }
  }
}
</code></pre>

[Fn::GetAtt Attributes](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference-getatt.html)

***

**Use cfn-init to install packages and customize the OS**



***

**Use stack policies to protect critical resources**

The policy below prevents the replacement of our NAT server instances during a stack update.

<pre><code>
{
  "Statement" : [
  {
    "Effect" : "Deny",
    "Action" : "Update:Replace",
    "Principal" : "*",
    "Resource" : "LogicalResourceId/*NATServer*"
    },
  {
    "Effect" : "Allow",
    "Action" : "Update:*",
    "Principal" : "*",
    "Resource" : "*"
   }
  ]
}
</code></pre>

***

**Control stack access with IAM**

The following prevents an IAM user assigned the policy from updating or deleting stacks with "VPC" in the stack name.

<pre><code>
{
  "Version" : "2012-10-17",
  "Statement" : [
    {
      "Action" : [
      "cloudformation:*"
      ],
      "Effect" : "Allow",
      "Resource" : "*"
    },
    {
      "Action" : [
      "cloudformation:DeleteStack",
      "cloudformation:UpdateStack"
      ],
      "Effect" : "Deny",
      "Resource" : "arn:aws:cloudformation:us-west-2:XXXXXXXX2745:stack/*VPC*"
    }
  ]
}
</code></pre>

***

**Verify service limits**

Check resource quotas via Trusted Advisor >> Performance >> Service Limits

[AWS Service Limits](http://docs.aws.amazon.com/general/latest/gr/aws_service_limits.html)

***

**Log CloudFormation API calls with CloudTrail**

Enable CloudTrail in all regions. CloudTrail is a service that captures API calls. Using the information collected in CloudTrail, you can determine what requests were made to CloudFormation.