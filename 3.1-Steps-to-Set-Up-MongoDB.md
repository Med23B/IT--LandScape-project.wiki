# the steps needed to host mongoDb 
### 1. Prerequisites

 * **Docker:** Ensure Docker is installed on your system. You can download it from the Docker website.
* **Docker Compose:** Make sure Docker Compose is installed.
### 2. Create a Project Directory
* Create a directory for your project if you don’t have one already.
###  3. open vs code and open the project directory and Create a docker-compose.yml File
 * Create a docker-compose.yml file in your project directory with the following content:

***


***
Explanation of the docker-compose.yml File
* **version**: Specifies the Docker Compose file format version.
* **services**: Defines the services to be run.
  * **mongo**: The name of the MongoDB service.
      * **image**: Specifies the MongoDB Docker image to use.
      * **container_name**: Names the MongoDB container.
      * **ports**: Maps the host port to the container port (27017 is the default MongoDB port).
      * **environment**: Sets environment variables for the MongoDB container (initial username and password).
      * **volumes**: Maps a Docker volume to the container’s data directory to persist data.
###  4. Start the MongoDB Container
Run the following command in your terminal to start the MongoDB container:`docker-compose up -d`

### 5. Verify the MongoDB Container
Ensure that the MongoDB container is running correctly with the following command: `docker-compose ps`
### 6. Accessing MongoDB
You can access the MongoDB instance using the MongoDB shell or a GUI client such as MongoDB Compass. To access the MongoDB shell from the container, run:

  `docker exec -it mongo mongo -u root -p examplepassword`
This command uses `docker exec`to run the MongoDB shell inside the running container.
