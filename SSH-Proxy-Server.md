<b>Steps to setup a SSH Proxy/bastion server</b>
<ol>
<li> Launch an AWS linux instance in a publicly accessible subnet within your VPC
<li> Associate an EIP (or public IP) with the new instance
<li> Assign the instance to a strict IAM Role policy
<li> The instance security group should only permit SSH from your location
<li> Perform a yum update and harden the OS { turn off unneeded services, enable selinux, etc. }
</ol>


***


<b>Setting up your local SSH config</b>

<pre><code>
ProxyCommand ssh -i &lt;proxy_pem_key&gt; -W %h:%p ec2-user@&lt;proxy_public_EIP_address&gt;
</code></pre>

Example <b>~/.ssh/config</b> file:

<pre><code>
# Proxy for my private subnets: vpc-9871c123 10.10.0.0/16
Host 10.10.*
    ProxyCommand ssh -i ~/aws/keys/bastion.pem -W %h:%p ec2-user@54.174.198.212
#
</code></pre>

<b>Logging into an instance located in a private subnet</b>
<p>
<pre><code>
ssh -l ec2-user -i &lt;private_instance_pem_key&gt; &lt;private_instance_ip_address&gt;
</code></pre>

Example:
<pre><code>
ssh -l ec2-user -i ~/aws/keys/my-keys.pem 10.10.245.42
Last login: Tue Jan 13 20:25:51 2015 from ip-10-10-244-4.ec2.internal

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|
...
[ec2-user@ip-10-10-245-42 ~]$ 
</code></pre>


<hr>


<b>Adding a pem key to your keychain (Mac OS)</b>
<p>
<pre><code>
ssh-add ~/aws/keys/my-keys.pem
Identity added: /Users/Dude/aws/keys/my-keys.pem (/Users/Dude/aws/keys/my-keys.pem)
</code></pre>

<b>Listing the keys in your keychain</b>
<p>
<pre><code>
ssh-add -l
2048 65:6d:9d:38:7d:7d:d8:bd:33:25:59:86:b7:c6:53:17 /Users/Dude/.ssh/id_rsa (RSA)
2048 40:e8:90:bd:c5:46:d4:08:b4:91:6f:5e:13:e0:c7:5a /Users/Dude/aws/keys/my-keys.pem (RSA)
</code></pre>

<b>Logging back into your private instance</b>
<br>
Example:
<pre><code>
ssh -l ec2-user 10.10.245.42
Last login: Tue Jan 13 20:54:26 2015 from ip-10-10-244-4.ec2.internal

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|
...
[ec2-user@ip-10-10-245-42 ~]$ 
</code></pre>

<b>Removing a pem key from your keychain</b>
<br>
<i>Note: The public key is required to remove it from the keychain.</i>
<pre><code>
ssh-add -d ~/aws/keys/my-keys.pub
Identity removed: /Users/Dude/aws/keys/my-keys.pub (my-keys)
</code></pre>

<b> Other notes: </b>
<p>
Specify the proxy via the "-o" ssh option
<pre><code>
ssh -l ec2-user -i &lt;private_instance_pem_key&gt; &lt;private_instance_ip_address&gt; -o ProxyCommand="ssh -i ~/aws/keys/bastion.pem -W %h:%p ec2-user@&lt;proxy_ip_adress&gt;"
</code></pre>