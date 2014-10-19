Building a new VPC using the AWS command line interface.  This VPC will consist of four subnets; two public and two private, in two availability zones for redundancy.  Once completed, we’ll have the foundation in which to deploy other AWS resources.

**Creating the VPC.**

`aws ec2 create-vpc --cidr-block 10.10.0.0/22 --instance-tenancy default`

`aws ec2 modify-vpc-attribute --vpc-id <vpc.id> --enable-dns-support`

`aws ec2 modify-vpc-attribute --vpc-id <vpc.id> --enable-dns-hostnames`

**Creating an internet gateway (igw)**

`aws ec2 create-internet-gateway`

`aws ec2 attach-internet-gateway --internet-gateway-id <igw.id> --vpc-id <vpc.id>`

