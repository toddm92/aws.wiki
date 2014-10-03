### ELB

**Describing**

`aws elb describe-load-balancers --load-balancer-names <lb-name>`

**Registering and removing instances**

`aws elb register-instances-with-load-balancer --load-balancer-name <lb-name> --instances <instance-id>`

`aws elb deregister-instances-from-load-balancer --load-balancer-name <lb-name> --instances <instance-id>`

**Viewing the health of your ELB instances**

`aws elb describe-instance-health --load-balancer-name <lb-name>`
