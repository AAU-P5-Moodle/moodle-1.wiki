### Plugin Overview
The LiveQuiz plugin is a Moodle Activity Module, which means it can be added to any Moodle course and placed in any course section. To integrate with the Moodle system, the plugin must adhere to a specific folder structure and include certain pre-defined .php files. For a deeper understanding of how an Activity Module operates, you can refer to the documentation here: [Moodle Activity Module Documentation](https://moodledev.io/docs/4.3/apis/plugintypes/mod).

In this overview, we will outline the files that are unique to the LiveQuiz plugin and those required by Moodle. We'll explain the overall purpose of these files, and for a more detailed explanation of the functions in the Moodle-specific files, please consult the provided documentation.

### Folder Structure
```bash
./livequiz
├── amd
│   ├── build
│   └── src
├── attempt.php
├── classes
│   ├── external
│   ├── models
│   ├── output
│   ├── repositories
│   └── services
├── db
├── lang
├── lib.php
├── mod_form.php
├── results.php
├── settings.php
├── style.css
├── templates
├── tests
│   ├── behat
│   └── phpunit
├── version.php
└── view.php
```


### How a user interacts with the plugin
![Plugin Overview](https://github.com/user-attachments/assets/f231e24c-080c-44b8-a946-3cc1d4c01a1d)

### Moodle Specific files