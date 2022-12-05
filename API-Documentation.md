# API Documentation
Our API is a Node.js server with Express.js

## Getting started
Instructions on running the application can be found [here].(https://github.com/JordanMRabideau/ISTE-432-Project/wiki/Deployment-Plan)

## File structure
### API
In the API directory, you will find controllers, models, and routes. 
* The controllers directory contains the campaign controller, which handles interactions with the MySql database.
* Models contain db.js, which establishes a connection to the database.
* Routes contain the campaign routes, which handle requests from the client and pass them to the controller.

### Dump
The dump directory contains sql scripts to initialize the database, as well as populate them with initial data.

## Dependencies
The API relies on the following dependencies to function:
* body-parser: Parses requests that are sent from the client.
* cors: Allows us to bypass cors policy for local development and hosting.
* dotenv: Allows for the use of environment variables.
* express: Handles routing.
* mysql2: Facilitates communication between node server and mysql database.