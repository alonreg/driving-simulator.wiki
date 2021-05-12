Pre-Experiment refers to the part that comes before the experiment. This part's goal is to explain the end user how to use the driving simulator, while also collecting user information with a few questions at the end. This section uses GIF's and images to ilustrate the gameplay.

# Random Settings
When routing to `https://driving-simulator-tau-test.web.app/`, which is the root page, the user will get a random redirect to one of 4 presets:
> 1173745299, 3528014733, 7230534658, 8455407314

Random Settings should be used when there're several parameters sets, and the user should be routed to one of them.
### Edit Random Settings
At `Redirector.jsx` file, change the following line to change the setting list to be used:

`  let id = getRandomFromArray([1173745299, 3528014733, 7230534658, 8455407314]);
`  (The numbers represent the parameters-sets names)

The following line controls the pre-experiment set:

`  let infoData = getRandomFromArray([3217492]);
`

# Custom settings
When a custom setting is needed, the url can be used to create a custom parameters set. Keep in mind the URL has 3 flags at the end, that helps create this custom set:
* First flag is the pre-experiment set's name. For example, `info-1`. It's advised to use meaningless, random, non-verbal names, such as `123XYZ` in order to prevent the user from changing to a different set.
* Second flag is either `1` or `2`. If set to `1`, than it will go to pre-experiment. Otherwise, it will go to the experiment.
* Third flag is the page number in the pre-experiment. It's written as `page-X`, while `X` is a positive number (`page-11` for example).
For example, here's a URL reffering to the 10th page at the pre-experiment part:
> https://driving-simulator-tau-test.web.app/test-1/ **info-1 / 1 / page-10**

***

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
Later, press the + button, and add a second page. Add content to this page, and move on to the next pages. You can always go back to edit previous pages. Deleting pages is not **currently** supported, so plan ahead.

### Setting Name
Choose a name to your pre-experiment set. Prefer to use non-verbal, random, meaningless names, such as "123XYZ". Names cannot be changed after submission. The Setting Name won't be changed when you move between different pages.

### Title
The title of the current page.

### Body
The main body of text, at the current page.


### Image 
An image or GIF can be added to a screen through the `Image / Question` box. To add an image, first capture it using windows snipping tool, or print-screen. Then, save the file, and upload it to [Firebase storage](https://console.firebase.google.com/u/0/project/driving-simulator-tau/storage/driving-simulator-tau.appspot.com/files). Last, copy the URL of the uploaded file to the `Image / Question` box.
Videos can be added through this box too. Just hit the "share" button on the youtube site, and copy the link. It should look like this: `https://youtu.be/Som3tH1ng`

### Questions
The last part of the pre-experiment section consists of questions. The body of the questions (e.g. the question itslef) should be inserted at the `body` text box. for example:
> What is your age?

The options for question's answer should be added to the `Image / Questions` text box. They should be written in the following format:
> option_1,option_2,option_3

Example: 
The question - `How are you?` would be inserted at the `body` text box. The `Images/Questions` text box will contain the following text:
>"fine,not fine,okay".

Please avoid adding a space between options (for example, **avoid:** `opt1 ,opt2`, or `opt1 , opt2`, or `opt1, opt2` - those examples contain too many spaces).

# Edit Pre-Experiment Set
In order to edit an existing pre-experiment set, go to:
> Settings > Pre-Experiment > Update sets of information (on the right)

### Choose Set
Choose which set to edit.

### Page Selector
Select which page to edit.

At the end of the edit, either press Update, if you want to update, or Clear, if you want to start over.