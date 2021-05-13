### EC2 Quickstart - On-demand instance example

* When creating an instance, specify tag and add SSH(added by default), HTTP, and HTTPS

* Confirm Add security group for HTTP/HTTPS

* SSH into the instance, follow directions given when you click connect on AWS dashboard <br/>
Example: <br />
`chmod 400 octo-key.pem`<br/>
`ssh -i "sample-key.pem" ec2-user@ec2-00-000-000-00.us-east-2.compute.amazonaws.com`

* Update server and install httpd
`sudo yum update`<br/>
`sudo yum install httpd -y`

* Start the Apache Web Server <br/>
`sudo service httpd start`

* Make it so Apache Web Server runs on server boot <br/>
`sudo chkconfig httpd on`

