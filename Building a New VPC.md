Build a new VPC using the AWS command line interface.  In this example, the VPC will consist of four subnets; two public and two private, in two availability zones for redundancy.  Once completed, we’ll have the foundation in which to deploy other AWS resources.

**Creating the VPC**

`aws ec2 create-vpc --cidr-block 10.10.0.0/22 --instance-tenancy default`

`aws ec2 modify-vpc-attribute --vpc-id <vpc.id> --enable-dns-support`

`aws ec2 modify-vpc-attribute --vpc-id <vpc.id> --enable-dns-hostnames`

**Creating an internet gateway (igw)**

`aws ec2 create-internet-gateway`

`aws ec2 attach-internet-gateway --internet-gateway-id <igw.id> --vpc-id <vpc.id>`

**Creating our four subnets** (in the N. Virginia region)

`aws ec2 create-subnet --vpc-id <vpc.id> --cidr-block 10.10.0.0/24 --availability-zone us-east-1a`

`aws ec2 create-subnet --vpc-id <vpc.id> --cidr-block 10.10.1.0/24 --availability-zone us-east-1b`

`aws ec2 create-subnet --vpc-id <vpc.id> --cidr-block 10.10.2.0/24 --availability-zone us-east-1a`

`aws ec2 create-subnet --vpc-id <vpc.id> --cidr-block 10.10.3.0/24 --availability-zone us-east-1b`

**Creating a route table and populating it with a default route**

`aws ec2 create-route-table --vpc-id <vpc.id>`

`aws ec2 create-route --route-table-id <rtb.id> --destination-cidr-block 0.0.0.0/0 --gateway-id <igw.id>`

**Associating the route table with our two public subnets**

`aws ec2 associate-route-table --subnet-id <subnet.id> --route-table-id <rtb.id>`

`aws ec2 associate-route-table --subnet-id <subnet.id> --route-table-id <rtb.id>`

**Creating a Network ACL**

`aws ec2 create-network-acl --vpc-id <vpc.id>`

`aws ec2 create-network-acl-entry --network-acl-id <acl.id> --rule-number 100 --protocol -1 --rule-action permit --cidr-block 0.0.0.0/0 --ingress`

`aws ec2 create-network-acl-entry --network-acl-id <acl.id> --rule-number 100 --protocol -1 --rule-action permit --cidr-block 0.0.0.0/0 --egress`

`aws ec2 describe-network-acls --filters Name=vpc-id,Values=<vpc.id> Name=default,Values=true`

`aws ec2 replace-network-acl-association --association-id <aclassoc.id> --network-acl-id <acl.id>`

...
