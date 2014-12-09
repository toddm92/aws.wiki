### Creating a R53 Subdomain

_Used in the example:_
Parent domain: mydomain.com.
Subdomain:     sub.mydomain.com.

**Create a new public hosted subdomain.**

`aws route53 create-hosted-zone --name sub.mydomain.com. --caller-reference testsubdomain`

Take note of the 4 name servers in the JSON output.

**Create a new NS record in the parent domain.**

`aws route53 change-resource-record-sets --hosted-zone-id <zone-id> --change-batch file://r53-batch.json`

r53 batch file:
<pre>
{
  "Comment": "Create a subdomain NS record in the parent domain",
  "Changes": [
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "test.adobecloudops.com",
        "Type": "NS",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "ns-1864.awsdns-41.co.uk"
          },
          {
            "Value": "ns-1254.awsdns-28.org"
          },
          {
            "Value": "ns-467.awsdns-58.com"
          },
          {
            "Value": "ns-638.awsdns-15.net"
          }
        ]
      }
    }
  ]
}
</pre>