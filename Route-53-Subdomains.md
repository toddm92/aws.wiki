### Creating a R53 Subdomain

_Used in the examples:_

<pre>
Parent domain: mydomain.com.
Subdomain:     sub.mydomain.com.
</pre>

**Summary Steps (From the AWS Console)**

Creating a new subdomain zone...

<ol>
<li> In the Amazon Route 53 console, click Create Hosted Zone.
<li> In the right pane, enter the domain name; sub.mydomain.com and an optional comment.
<li> Take note of the name servers assigned to the new subdomain.
<li> Below the right pane, click Create.
</ol>

From the parent domain...

<ol>
<li> In the AWS Route 53 console, click Go to Record Sets.
<li> Click Create Record Set.
<li> In the right pane, enter the subdomain name; sub.mydomain.com.  Type should be NS.
<li> In the value field, use the name servers from step 3 above.
<li> Below the right pane, click Create.
<li> Done!
</ol>


***

**Using the AWS CLI**

Create a new subdomain zone...

`aws route53 create-hosted-zone --name sub.mydomain.com. --caller-reference testsubdomain`

Take note of the name servers from the JSON output delegated to the new zone..  You'll need them in the next step to create a NS record in the parent domain.

Create a new NS record in the parent domain...

`aws route53 change-resource-record-sets --hosted-zone-id <parent-zone-id> --change-batch file://r53-batch.json`

r53 batch template file:
<pre>
{
  "Comment": "Create a subdomain NS record in the parent domain",
  "Changes": [
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "sub.mydomain.com",
        "Type": "NS",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "\<ns-1\>"
          },
          {
            "Value": "<ns-2>"
          },
          {
            "Value": "<ns-3>"
          },
          {
            "Value": "<ns-4>"
          }
        ]
      }
    }
  ]
}
</pre>
