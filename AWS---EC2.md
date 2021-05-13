### EC2 Quickstart - On-demand instance example

* When creating an instance, specify tag and add SSH(added by default), HTTP, and HTTPS

* Confirm Add security group for HTTP/HTTPS

* SSH into the instance, follow directions given when you click connect on AWS dashboard

* Start the Apache Web Server 
`sudo service httpd start`

* Make it so Apache Web Server runs on server boot 
`sudo chkconfig httpd on`

