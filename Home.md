# What is Doker
Docker" refers to a set of platform-as-a-service products that use OS-level virtualization to deliver software in packages called containers.
Containers are lightweight, portable, and self-sufficient, containing everything needed to run the software application: code, runtime, system tools, system libraries, and settings.
Docker enables us to package an application with all of its dependencies into a standardized unit, ensuring that it will run consistently on any infrastructure. With this we eliminate the "it works on my machine" problem that encountered when deploying software across different environments.
## Key elements of doker:
1. **Docker Engine**: This is the core of Docker, which is a lightweight runtime and tooling that manages Docker containers. It comprises several components, including a server, REST API, and a command-line interface (CLI) client.
2. **Docker Image**:A lightweight, standalone, executable package that includes everything needed to run a piece of software, including the code, runtime, libraries, and dependencies.Images are the basis for containers.
3. **Docker Container**: a container is a runtime instance of a Docker image. It is an isolated environment that encapsulates the application and its dependencies, running as a separate process on the host system. Containers can be started, stopped, moved, and deleted independently.
4. **Dockerfile:** A Dockerfile is a text file that contains instructions for building a Docker image. It specifies the steps needed to create an image, including the base image, environment setup, application configuration, and container execution settings.
5. **Docker Hub:** A cloud-based repository where Docker users can find, store, and share Docker images.

***

## How to Insatl Doker in your Operating System.
### Here are the general steps to install Docker for _Windows_:
1. Download the Docker Desktop installer.
* Once installed,double-click the installer to run it. 
* When prompted, ensure the Use WSL 2 instead of Hyper-V option on the Configuration page is selected or not depending on your choice of backend.
* Follow the installation wizard's prompts to complete the installation.  
* When the installation is done hit close and congrats now you have Doker desktop on your computer 
> If you faced problems in installing Doker you can follow the steps from her to help you in solving theme:https://docs.docker.com/desktop/install/windows-install (Doker Hub)
### Here are the general steps to install Docker for _macOS_:
1. Download the installer.
2. Double-click the downloaded`.dmg`file to mount the disk image. 
3. Drag the Docker icon to the Applications folder.
4. Open Docker from the Applications folder and follow the instructions to install Docker Desktop.

### Here are the general steps to install Docker for _Linux_:
Installing Docker can be a bit tricky because there are various Linux distributions. Here, I'll provide an example of how to install it on Ubuntu.
Below is a general method for Ubuntu:
1. sudo apt-get update
2. sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
3. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
4. sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
5. sudo apt-get update
6. sudo apt-get install docker-ce
### Sources for help if Fced with problems installing Doker.
1. You like to read and follow the steps her is your place:
* https://docs.docker.com/get-docker/
2. If you prefer video tutorials, there are many resources available on platforms like YouTube that can help you with installing Docker.
her is an example you can follow:
* For Windows and macOS:  https://youtu.be/8Ev1aXl7TGY?si=-FPW5fyJbn0T_vbq
* For linux -> Ubuntu  : https://youtu.be/O2Ec0iFD__o?si=qtkoaMfLcf8VrYE5

***
# Basic commands of Doker.
Docker has various basic commands, but I'm going to focus on just four. They are as follows:
1. **docker run**: This command is used to create and start a new container based on a Docker image.`docker run <image_name>` 
2. **docker build**: This command is used to build a Docker image from a Dockerfile. Here's the basic syntax of the docker build command:
`docker build [OPTIONS] PATH | URL | -`
* [OPTIONS]: Optional flags and options that you can pass to customize the build process,for example:
> *   `-t, --tag` --> Specifies a name and optional tag for the image being built `docker build -t myimage:latest `
> *   `--pull` --> Forces Docker to always pull the latest version of the base image before building. `docker build -t myimage:latest --pull `
* PATH | URL | -: Specifies the build context. This can be a local directory path containing the Dockerfile, a URL to a Git repository, or "-" to read the build context from stdin,example `./myapp` 
3. **docker ps**: This command is used to list all running containers.`docker ps`
4. **docker images**: This command is used to list all Docker images that are available on your system.`docker images`




