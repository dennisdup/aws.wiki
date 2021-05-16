After successful SSH into EC2 instance, we will follow the below steps to deploy a sample NodeJS application on the EC2 instance:
* Install NodeJS and NPM using nvm
* Install Git and clone repository from GitHub
* Install dependencies
* Run the application
* Configure security group to access via public URL
* Access the application in browser

### Install NodeJS and NPM using nvm
Install node version manager (nvm) by typing the following at the command line.<br/>
`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash`<br/>
Activate nvm by typing the following at the command line.<br/>
`. ~/.nvm/nvm.sh`<br/>
Use nvm to install the latest version of Node.js by typing the following at the command line.<br/>
`nvm install node`<br/>
Test that node and npm are installed and running correctly by typing the following at the terminal:<br/>
`node -v`<br/>
`npm -v`<br/>

### Install Git and clone repository from GitHub
Set permissions for var/www/html/appfolder<br/>
`sudo chgrp -R www /var/www/html/appfolder` <br/>
`sudo chmod -R 777 /var/www/html/appfolder` <br/>

To install git, run below commands in the terminal window:<br/>
`sudo yum update -y` <br/>
`sudo yum install git` -y <br/> <br/>
Just to verify if system has git installed or not, please run below command in terminal: <br/>
`git — version` <br/>
This command will print the git version in the terminal. <br/><br/>
Go to var/www/html and Run below command to clone the code repository from Github <br/>
`git clone https://github.com/your-repo.git` <br/>
