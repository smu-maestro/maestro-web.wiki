A variety of NPM scripts are configured in `package.json`. These are useful for managing and interacting with the three docker instances that contain the web app. To run a script, type `npm run <script-name>`. The following scripts are available:

### docker:up
Runs docker-compose to get the containers running and communicating. The containers will run in the background.

### docker:suspend
Pauses all containers.

### docker:resume
Un-pauses all containers.

### docker:halt
Stops all containers.

### docker:destroy
Destroys all container instances.

### docker:ssh-web
Launches a shell in the web container.

### docker:ssh-backend
Launches a shell in the backend container.

### docker:ssh-mongo
Launches a shell in the mongo db container.

### status
Returns the status of the three containers.