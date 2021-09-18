# Developer Build

## Prerequisites
* Install [NodeJS](https://nodejs.org/en/) NodeJS 14.7.x - the "LTS" version
* Your favourite IDE e.g. IntelliJ IDEA, Visual Code Studio, or Sublime text editor


## Clone the Project

git clone git@github.com:perfect-stack/perfect-stack.git


## Build & Run the server

1. From your command line terminal window cd into the "perfect-stack/server" directory

2. Install all of the server node packages with

npm install

This can take a while depending on the speed of your internet and will download thousands of files into the node_modules directory.

3. Build and run the server with the following command

npm run start:dev

This will build and run the server in development mode. Anytime it detects changes to source code it will automatically reload the server.

4. Test the server. The server is a REST API server listening on port 3080


## Build & Run the client

1. From your command line terminal window cd into the "perfect-stack/client" directory

2. Install all of the client node packages with

npm install

3. Build and run the client web server with

npm run start

This will start a "webpack" server for ReactJS development that automatically launches a web browser pointing at the first page of the application.



# Google Firebase Setup & Deploy

TODO...

