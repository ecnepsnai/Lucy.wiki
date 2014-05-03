The designer new, introduced in Beta 4, is how you build your forms for your users to fill out. Lucy is all about communication, so there's always a message field, however if you want to add some more input fields to make communication easier, the designer view is for you.

## Input Fields ##

Input fields are the input controls that your users will use to connect with you. There are 6 input fields that you can add and customize with Lucy:

1. Text Box
2. Dropdown Menu
3. Number Box
4. Range Box
5. Text Area
6. Check Box
7. Radio Button

To add fields, you must first sign in as an Administrator Account and go to the Design section.

## Input Settings ##

Each input has a default set of settings, and some can be customized further.  The default settings are:

* Input Name
* Input Label
* Input Help Text
* Required

### Input Name ###

The Input Name is a non-descriptive and unique identifier for the input.  This is mostly used for storing the data in the database.  While it is not required, it is a good idea to keep these names as alphanumeric only, starting with a letter.

### Input Label ###

The Input Label is what identifies the input on the form.  This should be a clear instruction as to what should be entered in the input.  For example, if you want the users name a good label would be "What's your name?"

### Input Help Text ###

The Input Help Text is further instruction if required for the input.  For example, if you are collecting a serial number, instructions as to where to find the number is what you would want to put in the help text.

### Required ###

The required setting simply denotes whether the input is required to complete the form.  This is accomplished through the `required` attribute in HTML5, and some browsers may not honor this.

### Input-specific Settings ###

Some inputs have more settings available to extend your configuration abilities.  For example, the text input can be limited to only number or letters.

## Required Inputs ##

There are 5 required inputs in Lucy, these are inputs that cannot be removed and will be shown to all users*.  You can change the input label and help text for these inputs, but not the input name.

1. Name
2. Email
3. Password
4. Message
5. Image

Name, Email, and Password are only shown to users who have not signed in, or are not logged in.  The Image input can be disabled globally by disabling Image Uploading in Settings.

### Image Input ###

The Image input can be disabled by disabling image upload globally in Lucy Settings.  Files are stored in `lucy-content/uploads` so the PHP process does need write permission to that directory.