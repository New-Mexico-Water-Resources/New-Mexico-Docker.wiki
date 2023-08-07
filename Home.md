# Welcome to the New-Mexico-Docker wiki!
We are going to walk through every process needed to get the New Mexico Water Rights ET Tool up and running on a Windows machine

First some useful keywords we will be using during this process.

### Keywords
WSL
> Windows Subsystem for Linux, the tool runs on the root of our computer, which is difficult to access only using the basic Windows operating system. We will be using a Linux interface to interact with this subsystem.

Ubuntu 
> A Linux interface for Windows, we will be using Ubuntu's command line to install all the requirements of the ET tool

VS Code 
> A text editor where we will use to add files into the New Mexico Docker folder on our computer to run the ET tool

Docker Desktop 
> The ET tool is divided into docker containers (like servers) to run specific processes to run the ET tool.

Docker Daemon 
> runs as a result of Docker Desktop, this must be running in order to use the ET tool

Docker Compose 
> this handles the Docker containers and will be used to start up the ET tool

Git Hub 
> A website for hosting coding projects and repositories, you are on Git Hub right now

Git Clone 
> this command will download the New Mexico Docker Code on your computer for you to run

sshkey 
> Git Hub security protocol, which is often required to successfully git clone through WSL


***

We will start by [installing WSL](https://github.com/New-Mexico-Water-Resources/New-Mexico-Docker/wiki/1.-Installing-WSL)



