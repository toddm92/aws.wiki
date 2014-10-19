Creating the VPC.
<pre><code>
aws ec2 create-vpc --cidr-block 10.10.0.0/22 --instance-tenancy default
aws ec2 modify-vpc-attribute --vpc-id \<vpc.id\> --enable-dns-support
aws ec2 modify-vpc-attribute --vpc-id <vpc.id> --enable-dns-hostnames
</code></pre>


