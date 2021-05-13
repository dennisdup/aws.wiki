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