
~/.ssh/config

<pre>
# Proxy for my private subnets: vpc-9871c123 10.10.0.0/16
Host 10.10.*
    ProxyCommand ssh -i ~/aws/keys/bastion.pem -W %h:%p ec2-user@54.174.198.212
#
</pre>

<pre>
ssh -l ec2-user -i ~/aws/keys/tmurchis-pem-keys.pem 10.76.245.42
Last login: Tue Jan 13 20:54:51 2015 from ip-10-76-244-4.ec2.internal

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|
...
</pre>

<pre>
ssh-add ~/aws/keys/my-keys.pem
Identity added: /Users/Dude/aws/keys/my-keys.pem (/Users/Dude/aws/keys/my-keys.pem)
</pre>

<pre>
ssh-add -l
2048 65:6d:9d:38:7d:7d:d8:bd:33:25:59:86:b7:c6:53:17 /Users/Dude/.ssh/id_rsa (RSA)
2048 40:e8:90:bd:c5:46:d4:08:b4:91:6f:5e:13:e0:c7:5a /Users/Dude/aws/keys/my-keys.pem (RSA)
</pre>

<pre>
ssh -l ec2-user 10.76.245.42
Last login: Tue Jan 13 20:25:26 2015 from ip-10-76-244-22.ec2.internal

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|
...
</pre>
