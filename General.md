The Maestro web application uses docker containers to manage the various components. The three containers are outlined below.

### maestro-web
The web server for the web front end. We are using Caddy to serve a Vue frontend.

### maestro-backend
The backend is running node.js on Alpine linux. We are using the Parse Platform to manage interactions with the database.

### mongo-db
The third container hosts the MongoDB database. Parse handles all interactions with the database.