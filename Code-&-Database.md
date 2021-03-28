Here you'll find information about the code base, and how to add to it, or edit it. For more information on the code, refer to the comments at the code.
All of the code can be found here at this Git. However, in order to maintain the app's security, no private keys are uploaded to the git. They should either be extracted from firebase, or obtained from another admin of the app. When setting up the code on another computer, 2 files should be added to `src`:
* `end.dev`
* `env.production`

Both of these files will hold their environments keys, that are necessary for getting data to, and from, the firebase service. Please use the `env.example` file as a template.

# Quick Start

The following stages are needed to set this app on a computer:
1. Download `[Node.js](https://nodejs.org/en/download/)`.
2. Clone this git.
3. Navigate to the repository's directory.
4. Enter `node install` to install all dependencies.

### Further Explanation Regarding `env.production` and `env.dev`

For each of the following, do as follows:
* `REACT_APP_API_KEY` - in `Project Settings`, copy the `Web API key`.
* `REACT_APP_AUTH_DOMAIN` - in `Project Settings`, replace `temp` with `Public-facing name`.
* `REACT_APP_DATABASE_URL` - in `Project Settings`, replace `temp` with `Public-facing name`.
* `REACT_APP_PROJECT_ID` - in `Project Settings`, copy the `Project number`. 
* `REACT_APP_STORAGE_BUCKET` - in `Project Settings`, replace `temp` with `Public-facing name` 
* `REACT_APP_MESSAGING_SENDER_ID` - in `Project Settings`, go to `Cloud Messaging`, copy `Messaging ID`.
* `REACT_APP_APP_ID` - in `Project Settings`, copy the `App ID`.
* `REACT_APP_MEASUREMENT_ID`- `unknown`

Make sure you copy production domain data to the `env.production`, and development domain data to `env.dev`.


The app was built using the [React](https://reactjs.org/) framework. The app uses a model of Backend as a service, meaning there's no backend code, but instead it uses Firestore for it's backend.
All processings are done at the frontend side (at the user's broweser). The backend serves the frontend with data from a [noSQL](https://en.wikipedia.org/wiki/NoSQL) database.

Here is an overview of the code structure:

### `Index.js`
The root file, which just routes to `<App />` at `app.js`.

### `App.js`
This js file holds routing and url-parameter managment. It controls where a URL routes to, and extracts the url-parameters from it. For example:

`<Route path="/:id/:urlInfoDataId/2" children={<Experiment />} />`

`:id` provides the parameters set id (parameters set name), and `:urlInfoDataID` provides the pre-experiment set id.

### `InfromationPage.js`
This files takes charge of the pre-experiment part, where users see a consent message, instructions, and are asked a few questions.

### `Experiment.js`
This file takes charge of the experiment section, managing the experiment flow, from start to end.

### `Settings.js`
This file takes charge of the settings section, where admin managment takes place. 

### `Firebase.js`
This is a module that handles all calls to firebase, and exports them so other components can use it.


### `Components` folder
This **folder** contains all sub-components in the app, such as `calculator.jsx` and `drivingConsole.jsx`.

### CSS
All of the stylesheet design in this app was made in seperate CSS files. Each CSS file holds the name of the page it's in charge of. For example, `experiment.css` is in charge of the `Experiment.js` file, and the `Experiment` component.

***

# Firebase
### Database Structure
The Firebase Cloud Firestore noSQL database handles the backend needs for this app.
At the root, there are 3 collections:
* `parameters` - saves all parameters sets. Each `parameters` document is named by it's name (`set-1` for example).
* `preExperiment` - saves all pre-experiment sets. Inside each set, there's a `bodyList` field which contains all bodies, a `titles` field, which contains each title, and `images` which contains both images and answer-options for the questions at the end.
* `sessions` - saves all user sessions, even multiple sessions for the same user. Each document inside `sessions` is a single unique **user**. Each user contains a field for each session they had. Each of this fields is named by the timestamp when the session began. To sum up: `sessions > user-id > timestamp of session`

### Authentication
Firebase is also used for authenticating users. Every user of the experiment is authenticated anonymously, with a cookie. This means that whenever he enters the experiment from the same browser (not in incognito mode), it's data will be kept under the same user.
Moreover, authentication is used for the Settings section of the app. To use it, one needs to add his user to the user list under `Authentication > Users`.

### Management
To manage the database, one first needs to gain permission for this project. Permissions can be changed under `Project Settings > Users and Permissions`.
Thinks to keep in mind to keep firebase working properly:
* Rules - under `Cloud Firestore > Rules` there are rules which can prevent certain users from changing the database. In case of a sudden problem, it's possible the rules are expired and needs to be updated with a newer date.
* TEST and PRODUCTION are seperated (!) and have seperated databases - Make sure you're using the correct one. Make sure to add users to both.

### Deployment
When an update is applied to the code, the app can be updated with a deployment. To automate the deployment proccess, 2 scripts were made, and they are available at:
> ...