# Project Explanation

This project demonstrates how to containerize a full-stack JavaScript
application using Docker and manage it using Docker Compose. The
application includes three microservices: a React frontend, a Node.js
backend, and a MongoDB database.

## Step 1: Setting Up the Project Structure

I started by confirming the project is organized into three main folders: 
- **client/** - contains the React frontend\
- **backend/** - contains the Node.js/Express backend\
- **docker-compose.yml** - used to manage all services together

Each service has its own Dockerfile to define how it should be built and
run.

------------------------------------------------------------------------

## Step 2: Writing Dockerfiles

### Backend

I updated the Dockerfile in the `backend` folder to ensure that it: 
- Uses a lightweight Node.js image (`node:18-alpine`) 
- Installs dependencies 
- Copies the application code 
- Exposes port 5000 
- Starts the server

### Client

The client Dockerfile: 
- Also uses `node:18-alpine` 
- Installs dependencies 
- Builds the React app /
- Serves it using a lightweight Node.js server on port 3000

------------------------------------------------------------------------

## Step 3: Setting Up Docker Compose

Next, I updated the `docker-compose.yml` file to manage all three
containers:
1. **MongoDB service** → uses the official `mongo` image and
includes a persistent volume for data storage. 
2. **Backend service** →
builds from the backend Dockerfile and connects to the MongoDB container
through the Docker network. 
3. **Client service** → builds from the
frontend Dockerfile and communicates with the backend container.

Docker Compose helps to start all three containers with a single
command:

``` bash
docker compose up --build
```

------------------------------------------------------------------------

## Step 4: Configuring the Database Connection

In the backend, I modified the MongoDB connection string so that the
backend can connect to the database container using its service name
defined in Docker Compose:

``` js
const MONGODB_URI = process.env.MONGODB_URI || 'mongodb://mongo:27017/yolomy';
```

------------------------------------------------------------------------

## Step 5: Running and Testing

Once the containers were built, I ran:

``` bash
docker compose up
```

I tested: 
- The backend connected successfully to the MongoDB database. 
- The React frontend was accessible on **http://localhost:3000**. 
- The backend API was running on **http://localhost:5000**.

I also verified that MongoDB data persisted even after stopping and
restarting the containers, which confirms the volume setup works
correctly.

------------------------------------------------------------------------

## Step 6: Building the Docker Images

### Backend
To build the backend image, I first navigated into the backend directory and used the following command:
```bash
docker build -t nyorojnr/yolo-backend:v1.0.0 ./backend
```
This command tells Docker to build the image from the `Dockerfile` in the current directory and tag it with my Docker Hub username and image name.

### Client
Similarly, for the frontend (client) application, I ran:
```bash
docker build -t nyorojnr/yolo-client:v1.0.0 ./client
```
This creates an image for the frontend application.

After building both images, I verified them locally with:
```bash
docker images
```
This command lists all the images with their sizes and tags.

---

## Step 7: Testing Images Locally
Before pushing to Docker Hub, I tested both images locally using Docker Compose:
```bash
docker-compose up
```
This starts both containers based on the configurations in `docker-compose.yml`.  
I accessed the backend API (e.g., at `http://localhost:5000`) and frontend UI (e.g., at `http://localhost:5173`) to confirm they worked correctly.

---

## Step 8: Pushing Images to Docker Hub
Once confirmed, I logged into Docker Hub:
```bash
docker login
```
Then I pushed both images:
```bash
docker push nyorojnr/yolo-backend:v1.0.0
docker push nyorojnr/yolo-backend:v1.0.0
```

This uploaded the built images to Docker Hub, making them available for deployment anywhere.

---

## Step 9: Updating `docker-compose.yml`
After pushing the images, I updated the `docker-compose.yml` file to use the new remote images instead of building from the local Dockerfile.  
I replaced the `build` directive with `image` references, like:

```yaml
services:
  backend:
    image: nyorojnr/yolo-backend:v1.0.0
    ports:
      - "5000:5000"

  client:
    image: nyorojnr/yolo-client:v1.0.0
    ports:
      - "5173:5173"
```

---

## Step 10: Pulling and Testing the Pushed Images
To simulate deployment on a clean environment, I ran:
```bash
docker-compose pull
docker-compose up -d
```
This pulls the images from Docker Hub and starts the containers in detached mode.

I then tested:
- The **backend API** endpoints to ensure they responded correctly.
- The **frontend UI** to confirm that it loaded and interacted with the backend properly.

---

## Step 11: Troubleshooting

During the process, I encountered some issues: 
- **Port conflicts:**
Solved by stopping other processes using ports 3000, 5000, or 27017.  
- **MongoDB connection errors:** 
Fixed by updating the connection string to use the container name instead of `localhost`.

------------------------------------------------------------------------

## Step 13: Documentation

I created/updated two files: 
- **README.md** - Contains setup steps for both the backend and frontend, including how to run the project using Docker Compose. 
- **explanation.md** - Provides a report of the steps taken, the problems encountered, and how they were solved.

------------------------------------------------------------------------

## Step 14: Conclusion
By containerizing both the backend and client, and publishing their images to Docker Hub, I made the project portable and easy to deploy across different systems.

This project demonstrates my understanding of:
- Building and tagging Docker images
- Managing multi-service environments with Docker Compose
- Using Docker Hub for image hosting and distribution
- Testing complete end-to-end deployments

In summary, this exercise enhanced my skills in containerization, service orchestration, and deployment automation