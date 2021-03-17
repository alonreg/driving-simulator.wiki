# Purpose
This wiki should help you understand how to use and manage the Driving-Simulator app. It both explain how to use the app, and how to change it under the hood. To understand the technical details under the hood, one should have basic understanding of Javascript and ReactJS, and also some knowledge on Firebase Cloud Firestore and noSQL.

# URL's
Here are a few internet addresses to help you find your way around the app.
### Production URL's
Settings:\
https://driving-simulator-tau.web.app/settings

Experiment:\
https://driving-simulator-tau.web.app/test-1/info-1/1/page-1

Firebase Database and Authentication managemnet:\
https://console.firebase.google.com/project/driving-simulator-tau/overview

### Test Domain URL's
Settings:\
https://driving-simulator-tau-test.web.app/settings

Experiment:\
https://driving-simulator-tau-test.web.app/test-1/info-1/1/page-1

Firebase Database and Authentication managemnet:\
https://console.firebase.google.com/project/driving-simulator-tau-test/overview

# General Instructions
The website has 2 main parts - the Experiment, and Settings.
* **Experiment:** This part includes the experiment, in which the end user will participate in a simulated driving test.
* **Settings:** This part controls multiple configurations that enable the admin to manage the experiment.

For managment purposes, the general workflow will be as such:
1. Log in at the settings page.
2. To create new parameters, go to Parameters tab.
3. Add a new parameters set - _X_.
4. To create a new Pre-Experiment set (text, images, and questions), go to Pre-Experiment tab.
5. Add a new pre-experiment set - _Y_.
6. For creating a link to an experiment with those new settings, just combine the new set's with the url: 
> https://driving-simulator-tau-test.web.app/ _**X**_ / _**Y**_ /1/page-1

After conducting an experiment, data can be viewed in the Log tab, at the settings page.


***

# TODO
1. Explain pre-text encoded text (such as `&nbsp`).
2. GIF capturing with LICEcap