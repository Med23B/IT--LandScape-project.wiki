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
## Dockerfile:
Dockerfile is a text file used to define the instructions needed to build a Docker image. It serves as a blueprint for creating a Docker container with all the necessary dependencies, configurations, and code.
Dockerfile is written by using simple syntax and contain a series of commands that are executed sequentially to build the desired image here a simple Dockerfile for building a Node.js application image

`FROM node:18-alpine` : Specifies the base image to use, which is the official Node.js 18 Alpine image. This image is based on Alpine Linux.

`WORKDIR /app` : Sets the working directory inside the container to /app. This is where subsequent instructions will be executed from.

`COPY . .` : Copies the application files from the host machine's current directory (where the Dockerfile is located) to the /app directory inside the container (.) The first (.) represents the source directory on the host, and the second . represents the destination directory in the container.

`RUN yarn install --production` : Runs the yarn install command inside the container to install dependencies specified in the package.json file. The --production flag ensures that only production dependencies are installed, excluding development dependencies.

`CMD ["node", "src/index.js"]` : Specifies the default command to run when the container starts. In this case, it runs the node src/index.js command, assuming that your Node.js application entry point file is located at src/index.js.

1. After making our docker file we save it in the root directory where the Node.js application project as you can see in the screen attached

![](https://github.com/Med23B/IT--LandScape-project/blob/main/Wiki_images/Dockerfile.png)  

2. after that Open a terminal or command of prompt of your choice and then navigate to the directory containing the Dockerfile and your application files.
3.  when your are at the right directory,run the following command to build the Docker image: 
* `docker build -t getting-started .` : This command will build a Docker image named **getting-started** using the Dockerfile ,The . at the end of the docker build command tells that Docker should look for the Dockerfile in the current directory.
## Starting App Container
Now that we have an image, let's run the application! To do so, we will use the docker run command:
* `docker run -dp 3000:3000 getting-started` : This command starts a container named **getting-started** in detached mode (-d) and (-p) creating a mapping between the host's port 3000 to the container's port 3000. Without the port mapping, we wouldn't be able to access the application.