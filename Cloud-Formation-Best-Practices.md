<center>
### AWS CloudFormation Goodies
</center>

### Validate your templates

Validating your templates will help catch syntax and dependency issues before using them.

`aws cloudformation validate-template --template-body file://myCFN.template.json`


***


### Use parameter constraints and AWS-specific parameter types

Parameter constraints can help catch invalid values before creating a stack.

Using parameter constraints.

<pre><code>
"InstanceType" : {
  "Type" : "String",
  "Default" : "m3.medium",
  "AllowedValues" : ["t2.micro", "m3.medium", "m3.large", "m3.xlarge"],
  "Description" : "Instance size."
},
"UserAMI" : {
  "Type" : "String",
  "Default" : "ami-044a2f6d",
  "AllowedPattern" : "ami-[a-z0-9]*",
  "Description" : "Your instance image."
},
</code></pre>

Using AWS-specific parameter types.

<pre><code>
UserKeys" : {
  "Type" : "AWS::EC2::KeyPair::KeyName",
  "Description" : "Your instance key pair name."
},
</code></pre>


***

### Use NoEcho to protect sensitive data

Your sensitive information will not be displayed.

<pre><code>
"DBPassword": {
  "NoEcho": "true",
  "Description" : "Master password",
  "Type": "String",
  "MinLength": "8",
  "MaxLength": "16"
}
</code></pre>
