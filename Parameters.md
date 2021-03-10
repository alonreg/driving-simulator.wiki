Parameters are the data pieces used in the experiment to decide on different characteristics of the experiment. Each experiment link has to contain exactly 1 parameters set in the URL. For example, if a set is called set-1, the test URL will be: https://driving-simulator-tau-test.web.app/set-1/something/x

# Create Parameters
In order to create a new parameters set, go to:
> Settings > Parameters tab

Here you can see the current available to use parameters, and underneath it, the add / edit paramerets section.
Under "Add New Parameter Set", enter your set's name. This name will later be used in the URL. It's advised to use a meaningless, non-verbal name, such as: _123XYZ_
This way, users won't be able to change parameters while having the experiment. A bad example would be: _level-2_, because users will be able to change it to _level-1_ or _level-3_

Here's some info about the different pieces of information you need to insert in a new parameter set:
### Vehicle Error (Number)
The error size that will be used in the logistic regression model, for the vehicle assesment.
### Human Error (Number)
same as Vehicle Error, but for the human assesment.
### Num. Of Obst. (Number)
Number of obstacles the user will encounter at the span of the experiment.
### Auto Mode First? (True / False)
If set to true, than AutoMode will be the mode which the user will start with. Otherwise, the user will start with manual.
### Calculation / Fail / Pass / Rescue / Success (Number)
Pointing for each action.
### Decision (ms) (number)
Miliseconds to wait before choosing a direction in AutoMode
### Wait max (ms) / Wait min (ms) (number)
Miliseconds to wait before encoutering a new obstacle - will be some random (uniform) number between min and max.
### k value
Set to 1.5

# Reading the parameters table
Here are some detailes about the titles in the table:
All titles are the same as the section above, with the following additions:
### k value, randoms (number, array)
Usually set to 1.5, and [-2.5, 2.5]
### Options
Edit button will change the mode to editing mode, for this specific row. Delete button will delete this specific parameters set.

# Edit Parameters
When pressing the Edit button, the interface below the table will change to edit mode, for this specific parameters set.
Change the parameters as necessary, and then pree the Update button bellow. To exit the edit mode, press Cancel.

# View Parameters in the Firebase console
In case of a problem with parameters, or with the table, debugging can be made through the [Firebase Console](https://console.firebase.google.com/u/0/project/driving-simulator-tau-test/firestore).
> Firebase Console > Cloud Firestore > Parameters (collection) > _choose parameters set_