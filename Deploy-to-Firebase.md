To deploy this application to Firebase you will need to upgrade your project's billing plan to the "Blaze" plan, but the free tier for this plan is still very generous and you would need a lot of users active in with the application before you'll need to pay anything.

## Deploy Server

These steps assume that you have already got the application running locally. If not there are some import setup steps in the "Getting Started" section of this Wiki that are needed to create the Firebase project and setup the FireStore database and you will need to do those first.

1. From the Firebase Console in the bottom left corner of the sidebar menu there will be an "Upgrade" button next to the current plan's "Spark Free $0/month"

2. Click Upgrade and fill out the various prompts that follow to active the pay as you go option.

3. cd perfect-stack/server

4. npm run build

5. firebase deploy --only functions

It will be a little slow the first time, subsequent deploys will be a lot faster.

6. The "api" function should now be visible in the Firebase console with a URL something like; https://us-central1-perfect-stack-demo.cloudfunctions.net/api

7. You can make a browser request to this URL and you should be able to get back an API response of something like;

Health check ok at: 2021-09-24T21:49:36.551Z


## Deploy Client

To deploy the Client these instructions are based on uploading the ReactJS files into the Firebase Hosting product.

1. cd perfect-stack/client

2. npm run build:prod

3. deploy the ReactJS files with the following command

```
% firebase deploy --only hosting
```

You should then see something like....

```
=== Deploying to 'perfect-stack-demo'...

i  deploying hosting
i  hosting[perfect-stack-demo]: beginning deploy...
i  hosting[perfect-stack-demo]: found 20 files in build
✔  hosting[perfect-stack-demo]: file upload complete
i  hosting[perfect-stack-demo]: finalizing version...
✔  hosting[perfect-stack-demo]: version finalized
i  hosting[perfect-stack-demo]: releasing new version...
✔  hosting[perfect-stack-demo]: release complete

✔  Deploy complete!

Project Console: https://console.firebase.google.com/project/perfect-stack-demo/overview
Hosting URL: https://perfect-stack-demo.web.app

```




