### Plugin Overview
The LiveQuiz plugin is a Moodle Activity Module, which means it can be added to any Moodle course section. To integrate with the Moodle system, the plugin must adhere to a specific folder structure and include certain pre-defined .php files. For a deeper understanding of how an Activity Module operates, you can refer to the documentation here: [Moodle Activity Module Documentation](https://moodledev.io/docs/4.3/apis/plugintypes/mod).

In this overview, we will outline the files that are unique to the LiveQuiz plugin and those required by Moodle. We'll explain the overall purpose of these files, and for a more detailed explanation of the functions in the Moodle-specific files, please consult the provided documentation.

### Folder Structure
This is an overview of the most important folders and files in the LiveQuiz activity
```bash
./livequiz
├── amd
│   ├── build            # Contains linted, minified, and packaged JavaScript/CSS files from the src folder, ready to be served by Moodle. (MDL)
│   └── src              # Contains JavaScript used in Mustache templates to enable dynamic content display.  (MDL)
│       ...
│       └── repository.js # Contains functions that interact with external .php backend functions, essentially serving as our API.   (MDL)
├── attempt.php           # Handles quiz attempts, responsible for setting up the session, and querying quiz data from DB to use in templates
├── classes
│   ├── external         # Includes classes for defining web services. The functions we call when interacting with the backend from repository.js  (MDL)
│   ├── models           # Contains classes that define data models we use in the backend
│   ├── output           # Handles rendering and generating output for templates and UI elements.
│   ├── repositories     # Manages data retrieval and operations for the different model classes
│   └── services         # Provides reusable services for querying db. 
├── db                   # Contains database schema files  (MDL)
├── lang                 # Stores language files to support multi-language functionality in the plugin.  (MDL)
├── lib.php              # Contains the functions for creating, updating and deleting(DOES NOT WORK) an activity  (MDL)
├── mod_form.php         # Defines the settings form for configuring the activity when creating it in a course   (MDL)
├── results.php          # Handles querying DB for the specific participation, and hence the results of the student
├── settings.php         # Defines site-wide settings for the plugin in the Moodle administration interface.  (MDL)
├── style.css            # Defines custom styles for the WHOLE LiveQuiz plugin.
├── templates            # Contains Mustache template files used for rendering HTML output
├── tests                
│   ├── behat            # Stores Behat test cases for the UI
│   │   └── behat_mod_livequiz.php # Defines custom functions used for UI tests.
│   └── phpunit          # Contains PHPUnit test cases for unit testing the plugin's PHP code.
├── version.php          # Specifies the plugin's version   (MDL)
└── view.php             # Displays the main interface for users interacting with the LiveQuiz activity. The "entrypoint" for the plugin  (MDL)
```


### How a user interacts with the plugin
We could spend a bunch of time explaining what each file in the folder structure does. Instead we will illustrate how a user travels through the plugin, and what files he meets at what stages in his interaction

![Plugin Overview](https://github.com/user-attachments/assets/f231e24c-080c-44b8-a946-3cc1d4c01a1d)

### view.php

The first file the user meets. This file is mandatory in a Moodle Activity module and serves as the "entrypoint" for our user interaction. It ensures the user is logged in and has the necessary permissions to access the module. Depending on the user's capabilities, it renders either the teacher's or the student's view of the live quiz. It sets up the page context, includes necessary styles, queries the DB and creates an instance of a LiveQuiz that can be used in the backend, and outputs the appropriate content using Moodle's rendering system. All .php files which format and pass data to mustache templates are situated in the **output** folder and contain the substring __page_

### index_page_student.php (In output folder)

A student is shown two things when he has entered the LiveQuiz plugin:
* The index page, where other templates are rendered (defined in index_page.mustache)
* A button to take the livequiz (defined in take_quiz_button.mustache) 
* A list of his previous participations (defined in participations_section.mustache)

This file is reponsible for preparing a data object to pass to the templates in order render them. This data object is based on the LiveQuiz instance queried from the database. All .php files in the output folder have the same responsibillity: Prepare data for a template.

### index_page_teacher.php (In output folder)

A student is shown two things when he has entered the LiveQuiz plugin:
* The index page, where other templates are rendered (defined in index_page.mustache)
* A button to take the livequiz (defined in take_quiz_button.mustache) 
* A list of his previous participations (defined in participations_section.mustache)

This file is reponsible for preparing a data object to pass to the templates in order render them. This data object is based on the LiveQuiz instance queried from the database. All .php files in the output folder have the same responsibillity: Prepare data for a template.

### Moodle Specific files