### Docker basic commands

- List all Docker images on your machine:

  ```
  	docker images
  ```

- List all running Docker containers:

  ```
  	docker ps
  ```

- List all Docker containers (including stopped ones):
  ```
  	docker ps -a
  ```
- Stop a running Docker container:

  ```
  	docker stop [container-id or container-name]
  ```

- Remove a Docker container:

  ```
  	docker rm [container-id or container-name]
  ```

- Remove a Docker image:

  ```
  	docker rmi [image-id or image-name]
  ```

- Remove all stopped containers:

  ```
  	docker container prune
  ```

- Remove all unused images:

  ```
  	docker image prune
  ```

- Remove all unused images, containers, volumes, and networks:

  ```
  	docker system prune
  ```

- View logs of a Docker container:

  ```
  	docker logs [container-id or container-name]
  ```

- Create Docker network:

  ```
  	docker network create [network-name]
  ```

- List Docker networks:

  ```
  	docker network ls
  ```

- Inspect Docker network:

  ```
  	docker network inspect [network-name]
  ```

- Connect a Docker container to a network:

  ```
  	docker network connect [network-name] [container-id or container-name]
  ```

- Remove Docker network:

  ```
  	docker network rm [network-name]
  ```

- Create Docker volume:

  ```
  	docker volume create [volume-name]
  ```

- List Docker volumes:

  ```
  	docker volume ls
  ```

- Remove Docker volume:

  ```
  	docker volume rm [volume-name]
  ```

- Inspect Docker volume:

  ```
  	docker volume inspect [volume-name]
  ```

### Set up Docker for node environment

- create docker image for node-util

  - Create a folder named up to your preference, e.g., `node-util`.
  - Inside that folder, create a file named `Dockerfile` with the following content:
  - Select a base image that includes Node.js stable `alpine` version:

  ```
  	FROM node:24-alpine
  	WORKDIR /app
  ```

  - Open a terminal, navigate to the folder you created, and run the following command to build the Docker image:

  ```
  	docker build -t node-util:latest .
  ```

- run docker container for node-util for a project.

  - Now create a folder for your project, e.g., `my-node-project`, and navigate into it and open it with vs code.
  - Then Run the following command in the terminal to start a Docker container with the Node.js environment:

  ```
  	docker run --name [container-name] -w /app -v "$(pwd)":/app -it --rm node-util:latest
  ```

  - Install project dependencies and start coding inside the container.

  ```
  	docker exec -it node-util [your dependency installation or command here]
  ```

- Now create a image for this project.

  - To create a Docker image for your project, you can use the following command:

  ```
  docker build -t [your project name]:[your project version or tag]
  ```

- Now create a container for the project image.

  - To run a Docker container for your project image with bindmount for sync with host machine, use the following command:

  ```
  docker run --name [your project container name] -w /app -v app/node_modules -v "$(pwd)":/app -it --rm [your project name]:[your project version or tag]
  ```
