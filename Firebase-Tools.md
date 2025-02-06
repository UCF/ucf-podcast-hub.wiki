The [Firebase development platform](https://firebase.google.com/) is a set of tools offered by Google for things like web hosting, application hosting, NoSQL database, realtime database and AI powered services. The primary goal of the initial platform was to provide tools that could be used to quickly build out mobile and web applications that might need to share resources such as a database, realtime messaging or file storage.

While the service was initial geared towards mobile app development, the tools geared towards web experiences are conveniently grouped within the service, making it a desirable platform to build simple frontend interfaces that need a simple datastore back behind them.

This documentation will layout the process by which we will utilize these services, and how we will deploy our code to the platform.

## Firebase Services Used in this Project

1. A Firebase Project within the [Firebase console](https://console.firebase.google.com).
2. A [Firestore](https://firebase.google.com/docs/firestore) database within the project - this is our NoSQL database where we'll store our data.
3. [Cloud Storage](https://firebase.google.com/docs/storage) to store copies of show images and podcast episodes.
4. [Hosting](https://firebase.google.com/docs/hosting) to store our website. The site could be hosted anywhere, we're just using the built-in hosting for simplicity.
5. And we will need to create a [Web Application](https://firebase.google.com/docs/web/setup) within the project, which will configure the project to allow for connections to the above services from a webpage.

## Creating the Project

From within the [Firebase Console](https://console.firebase.google.com), you'll want to click on the large "Create a project" button and follow the prompts. Since we're creating a DEV project to begin with, we might want to include "DEV" in the name of the project: UCF-Podcast-Hub-DEV, for example.

Once we've decided on a name, we need to decide if this project needs Google analytics enabled. This is a question for our SEO specialists on the team, but is probably not necessary for a DEV project. However, the application code has to account for analytics not being enabled on a project. For now, we can uncheck the toggle and go ahead and create the project. It will take a few moments, but once it id finished, you should be able to move forward to the Project Dashboard.

## Creating a Firestore Database

At this point, we need to enable all the features we're going to be using on the project, starting with the Firestore database. As with most of the services, it is really just a matter of finding the service under the dropdown menu on the left that reads "Build", and then clicking on the "Get Started" or, in this case, "Create Database" button.

You will be prompted to enter some information about the database. In most situations, there is no need to enter anything into any of these fields. By not adding a database name, you're creating the "default" database that will automatically gets used if a name isn't provided. Additionally, Google will usually pick the best data center location to use, so this can be kept as the default as well.

On the next screen, you will be prompted to choose which access rules should be used for the database. These rules are controlled by the developers on the project, and the rules can be version controlled within the project. The very nature of the database product is that access to it is controlled by the application itself, so there is no need to configure anything on this during the initial setup. Using the recommended setting is recommended!

***

## Cloud Storage

The Cloud Storage setup process is very similar to that of the Firestore setup. You will find the service on the left "Build" dropdown, and click "Get Started". The service will be enabled, and since we already chose a data center when setting up the Firestore, the choice of data center is now set project wide.

Note: The Cloud Storage service is only available on paid plans, so you may have to enable the "Pay as you go" plan on the project prior to enabling this.

## Hosting

Enabling hosting is very simple. Again, we'll find the service on the left "Build" dropdown menu, and click "Get Starting." This will have a series of instructions that are intended for a developer to follow - these can be ignored. These instructions are intended to help setup the project that will be utilizing the Firebase project, and can be accomplished in a lot of different ways. Once the hosting is setup, a URL will be active on the project showing a success screen.

## Web Application

From the Project Settings, there is a dialog at the bottom of the screen that allows for the creation of an Android, Apple or Web project. Choose the web application, name it appropriately, and then complete the dialog to create the application.

Once the project is created, a JavaScript snippet will appear on the screen with instructions on how to get a project started using the Firebase SDK. These values are important to the developer building the application out, as it's what's used to connect to the services we just created. The values can always be retrieved from the Firebase console, but it is probably a good idea to store them separately in our secrets management tool.

```js
// Import the functions you need from the SDKs you need
import { initializeApp } from "firebase/app";
import { getAnalytics } from "firebase/analytics";

// TODO: Add SDKs for Firebase products that you want to use
// https://firebase.google.com/docs/web/setup#available-libraries

// Your web app's Firebase configuration
// For Firebase JS SDK v7.20.0 and later, measurementId is optional\
const firebaseConfig = {
  apiKey: "*********************************",
  authDomain: "<some-url>.firebaseapp.com",
  projectId: "<the-name-of-your-project>",
  storageBucket: "<the-name-of-your-project>.firebasestorage.app",
  messagingSenderId: "***************",
  appId: "*:**************:web:***********************",
  measurementId: "<Your-Google-Analytics-Property-ID"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);
const analytics = getAnalytics(app);
```