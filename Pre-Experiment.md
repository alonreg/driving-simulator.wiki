Pre-Experiment refers to the part that comes before the experiment. This part's goal is to explain the end user how to use the driving simulator, while also collecting user information with a few questions at the end. This section uses GIF's and images to ilustrate the gameplay.
Keep in mind the URL has 3 flags at the end, that helps navigate to the correct position at the pre-experiment part:
* First flag is the pre-experiment set's name. For example, info-1. It's advised to use meaningless, random, non-verbal names, such as "123XYZ" in order to prevent the user from changing to a different set.
* Second flag is either 1 or 2. If set to 1, than it will go to pre-experiment. Otherwise, it will go to the experiment.
* Thirdflag is the page number in the pre-experiment. It's written as page-X, while X is a positive number (page-11 for example).
For example, here's a URL reffering to the 10th page at the pre-experiment part:
> https://driving-simulator-tau-test.web.app/test-1/ **info-1 / 1 / page-10**

# Pre-Experiment Structure
The pre-experiment section has 3 main parts, in the following order:
1. Consent - the user needs to agree to terms and conditions of the experiment.
2. Instructions - a manual on how to participate in the experiment, containing text and images / GIF's.
3. Questions - a few questions, about age, gender, education etc. 

# Create a New Pre-Experiment Set
In order to create a new set, go to:
> Settings > Pre-Experiment > Add new sets of information (on the left)

### Page Selector
![page numbering](https://firebasestorage.googleapis.com/v0/b/driving-simulator-tau-test.appspot.com/o/wiki%2Fpagenumbers.PNG?alt=media&token=56bcbce6-8979-4b36-adfd-2c350f8d3278)

The Page Selector lets you edit multiple pages, and creating new ones. First, edit page 1.
Later, press the + button, and add a second page. Add content to this page, and move on to the next pages. You can always go back to edit previous pages. Currently, deleting pages is not supported, so plan ahead. Also, adding pages after submission is not supported.

### Setting Name
Choose a name to your pre-experiment set. Prefer to use non-verbal, random, meaningless names, such as "123XYZ". Names cannot be changed after submission. The Setting Name won't be changed when you move between different pages.

### Title
The title of the current page.

### Body
The main body of text, at the current page.

### Image / Questions
This box can either have an image url, such as _https://googleapis.com/image.png_ or questions for the question part of the pre-experiment section.
The question body ("what is your age?" for example) should be written at the Body box. The question options, would be entered in the following format:
> option1,option2,option3,etc
For example, the body of page 11 would have: "What is your age?", and the Image/Questions box would have: "10-20,21-22,23-30,31+".
Another example: Body - "How are you?", Images/Questions - "fine,not fine,okay". Please avoid adding a space between options (for example, **avoid:** "opt1 ,opt2", or "opt1 , opt2", or "opt1, opt2").

# Edit Pre-Experiment Set
In order to edit an existing pre-experiment set, go to:
> Settings > Pre-Experiment > Update sets of information (on the right)

### Choose Set
Choose which set to edit.

### Page Selector
Select which page to edit.

At the end of the edit, either press Update, if you want to update, or Clear, if you want to start over.