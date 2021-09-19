These are the instructions for how to clone the perfect-stack codebase and get started by running it locally and then how to deploy it into the Google Cloud platform.


## Prerequisites
* Install [NodeJS](https://nodejs.org/en/) NodeJS 14.7.x - the "LTS" version
* Your favourite IDE e.g. IntelliJ IDEA, Visual Code Studio, or Sublime text editor


## Clone the Project

git clone git@github.com:perfect-stack/perfect-stack.git


## Create your Firebase Project

The current codebase is based on using Firebase.
* Firebase Hosting - for web serving the ReactJS application files
* Firebase Functions - for running the NestJS API layers
* Firebase Firestore - for persisting the data in a NoSQL database

Other architectures including other cloud providers and also a relational database approach are planned in the future, but for now the easiest way to run the code is to setup a Firebase project. With no relational database or Docker containers Firebase is an extremely cheap way to run an application with a generous free tier. 

 
Create an account and login to Firebase console [https://console.firebase.google.com/](https://console.firebase.google.com/)

Create a Firebase project. You can call it anything but for this example it has been called "perfect-stack-demo". Since Firebase names have to be globally unique you may find that Firebase appends a few random letters to whatever name you choose.

From project page of the Firebase project you now need to "Add an app to get started". Click on the button with the </> symbol to add a web application.

You can call the web application the same name as the project, or something different if you want. 

Check the checkbox to "Also setup Firebase Hosting for this app"

**Add firebase SDK**. Now it will give you some instructions of how to use npm to setup the Firebase SDK. This has already be done in the perfect-stack code, you just need to convert the following values from their example into the .env file in the perfect-stack client directory.

```ts
const firebaseConfig = {
  apiKey: "AIzaSyBx9GKGHbH8SLma0CjtlEszdDRXqg0AIGk",
  authDomain: "perfect-stack-demo.firebaseapp.com",
  projectId: "perfect-stack-demo",
  storageBucket: "perfect-stack-demo.appspot.com",
  messagingSenderId: "460175115907",
  appId: "1:460175115907:web:2bf054755793cc90f87db6",
  measurementId: "G-6YHKVE0WMX"
};
```

The .env file in the perfect-stack client directory needs to look like this; 

```Java Properties
REACT_APP_API_KEY=AIzaSyBx9GKGHbH8SLma0CjtlEszdDRXqg0AIGk
REACT_APP_AUTH_DOMAIN=perfect-stack-demo.firebaseapp.com
REACT_APP_PROJECT_ID=perfect-stack-demo
REACT_APP_STORAGE_BUCKET=perfect-stack-demo.appspot.com
REACT_APP_MESSAGING_SENDER_ID=460175115907
REACT_APP_APP_ID=1:460175115907:web:2bf054755793cc90f87db6
```


Click next to continue

**Install the Firebase CLI tools**. These are what you will use to deploy the perfect-stack web application up into Firebase hosting.

```bash
npm install -g firebase-tools
```

**Deploy to Firebase Hosting**. These are some hints and instructions about what to do next. Firebase init has already been done in the perfect-stack codebase so you don't need to do that and the firebase deploy step is included in the next set of instructions.

It's a good idea to do a "firebase login" at this point just to make sure everything it working so far. This will popup your default browser and prompt you through a login process. You need to do this in order to deploy the application into Firebase.

```bash
firebase login
```


## Build & Run the server Locally

You need to edit the "perfect-stack/server/.firebaserc" file and change the change the "projects" "default" value to be the name of your project. It should look something like the following;

```ts
{
  "projects": {
    "default": "perfect-stack-demo-or-whatever-you-called-your-project"
  }
}
```


1. From your command line terminal window cd into the "perfect-stack/server" directory


2. Install all of the server node packages with

```bash
npm install
```

This can take a while depending on the speed of your internet and will download thousands of files into the node_modules directory.

3. Build and run the server with the following command

```bash
npm run start:dev
```

This will build and run the server in development mode. Anytime it detects changes to source code it will automatically reload the server. The first time this is run it will load some test data into the database, so it might take a little while to start properly.

```bash
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [NestFactory] Starting Nest application...
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [InstanceLoader] HttpModule dependencies initialized +16ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [InstanceLoader] JwtModule dependencies initialized +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [InstanceLoader] ConfigHostModule dependencies initialized +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [InstanceLoader] AppModule dependencies initialized +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [InstanceLoader] PersonModule dependencies initialized +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [InstanceLoader] ConfigModule dependencies initialized +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [InstanceLoader] AuthenticationModule dependencies initialized +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [RoutesResolver] AppController {}: +2ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [RouterExplorer] Mapped {, GET} route +1ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [RoutesResolver] AuthenticationController {/authentication}: +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [RoutesResolver] PersonController {/person}: +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [RouterExplorer] Mapped {/person/query, GET} route +1ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [RouterExplorer] Mapped {/person/:id, GET} route +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [RouterExplorer] Mapped {/person, POST} route +0ms
[Nest] 9832   - 09/19/2021, 8:01:02 PM   [PersonService] findAll pageNumber = undefined, nameCriteria = null
[Nest] 9832   - 09/19/2021, 8:01:03 PM   [NestApplication] Nest application successfully started +1164ms
[Nest] 9832   - 09/19/2021, 8:01:05 PM   [PersonService] Parsed and created 3000 Person documents
```






4. Test the server. The server is a REST API server listening on port 3080


## Build & Run the client Locally

1. From your command line terminal window cd into the "perfect-stack/client" directory

2. Install all of the client node packages with

```bash
npm install
```

3. Build and run the client web server with

```bash
npm run start
```

This will start a "webpack" server for ReactJS development that automatically launches a web browser pointing at the first page of the application.



