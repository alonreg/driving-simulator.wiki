In order to collect user's data, the user will participate in a questionnaire before the experiment starts.

# Creating New Questions Sets
To create a new questions set, go to the `Questions` tab at the `Settings` page.
Choose an ID (keep in mind the ID should be unique, and also that it's visible to the participants of the experiment). You won't be able to change the ID at a later stage. For each question, you can choose a title (the question itself), type, answers (options), and filters.

## Title
The title of the question is the question itself. For example: `What is your age?`.
## Answers
The `Answers` will hold all options for this question's answers. For example: `18-25,25-30,30-54` will display 3 options for the age question.
## Type
You can choose a type out of 4 options:
* Deafult - the options will display vertically.
* Likert Scale (Integers) - the options will display horizontally. The value will be of the index of the option. For example, if the options were `Good,Very Good,Extremely Good`, than the value of `Extremley Good` would be 3.
* Likert Scale (Strings) - the options will display horizontally. The value will be of the text of the option. For example, if the options were `Good,Very Good,Extremely Good`, than the value of `Extremley Good` would be `Extremley Good`.
* Text Box - the user will be able to answer open questions by writing text in the text box.
## Filters
Filters are used for filtering unwanted users. There are 2 reasons to remove a user from the experiment:
* Demographic - the user's demographic background does not fit the experiment.
* Attention - the user didn't give enough attention to the study. 

There are 2 types of filters:
* `Math operation` - for math operations on the answer. The operations supported are: `<, >, >=, <=, ==`. For example, if you wish to filter users that have a `1` value in their answer, simply write `>1` in the filter.
* `Includes` - for choosing specific answers for moving to the next step. For example, if you wish to filter users that didn't choose `Yes`, you can simply write `Yes` in the filter, and only those who chose `Yes` will move to the next stage.


# Editing Existing Questions Sets


# Setting a new question set as the default Questions Set


# Different types of Questions Sets


# Filters