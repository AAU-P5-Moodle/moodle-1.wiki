# Service - Connecting Javascript with PHP
The services are what specify what functions the JavaScript can call within PHP.<br>
[Link to Moodle's documentation of services](https://moodledev.io/docs/4.5/apis/subsystems/external/writing-a-service)


## The 4 necessary files
When creating a service to allow JavaScript to call a function in PHP 4 files are necessary to create/edit.<br>
These files are:
- **db/services.php (edit)**
- **classes/external/name_of_class.php (create)**
- **amd/src/repository.js (edit)**
- **amd/src/JS_file_that_calls_php_function.js (create/edit)**

## db/services.php
The services.php file is the file that defines what functions that the PHP should allow to be called by the Javascript.<br>
In this file there is a list of functions that is defined, here is an example of a function:
```bash
'mod_livequiz_save_question' => [
        'classname'   => 'mod_livequiz\external\save_question',
        'description' => 'Save a question.',
        'type'        => 'write',
        'ajax'        => true,
        'services'    => [MOODLE_OFFICIAL_MOBILE_SERVICE],
    ],
```
We only need to edit the classname and the description. Here it is important that the classname links to the correct class in the external folder.

## classes/external/name_of_class.php
This is the class that will be called when calling from the JavaScript.<br>
This class **must** have three methods: execute, execute_parameters, and execute_returns.
### execute
This is the method that will be called from the JavaScript, this is where the logic should be placed. (One can make other methods within the class to call)<br>
Here is an example of the execute method of the save_question class, that also calls a private static function of the class:
```bash
public static function execute(array $questiondata, int $lecturerid, int $quizid): array {
        self::validate_parameters(self::execute_parameters(), [
            'question' => $questiondata,
            'lecturerid' => $lecturerid,
            'quizid' => $quizid,
        ]);
        $services = livequiz_services::get_singleton_service_instance();
        $livequiz = $services->get_livequiz_instance($quizid);// Get livequiz object and add the new question to it.
        $questionid = $questiondata['id'];
        if ($questionid === 0) {// The question is new.
            $livequiz->add_question(self::new_question($questiondata));
        } else if ($questionid > 0) {// The question is already in the database.
            // Get the question from the livequiz and set new attributes.
            $question = $livequiz->get_question_by_id($questionid);
            self::set_question_attributes($question, $questiondata);
        }

        try {
            $livequiz = $services->submit_quiz($livequiz, $lecturerid);// Submit the livequiz to the database.
            $templatelivequiz = $livequiz->prepare_for_template();
            $templatequestions = $templatelivequiz->questions;
            return $templatequestions;
        } catch (dml_exception $dmle) {
            debugging('Error inserting livequiz into database: ' . $dmle->getMessage());
            throw $dmle;
        }
    }
```
The first thing that the execute method should do is call the execute_parameters method, which will verify that the arguments are of the correct type.

### execute_parameters
This method will check that the arguments are of the correct type.<br>
See the documentation for a more thorough walkthrough: [execute_parameters](https://moodledev.io/docs/4.5/apis/subsystems/external/writing-a-service#defining-parameters)
Here an example from the save_question class:
```bash
public static function execute_parameters(): external_function_parameters {
        return new external_function_parameters([
            'question' => new external_single_structure([
                'id' => new external_value(PARAM_INT, 'ID'),
                'title' => new external_value(PARAM_TEXT, 'Title'),
                'description' => new external_value(PARAM_TEXT, 'Description of Question'),
                'explanation' => new external_value(PARAM_TEXT, 'Explanation of Question'),
                'type' => new external_value(PARAM_INT, "Type of the question as integer"),
                'answers' => new external_multiple_structure(
                    new external_single_structure([
                        'description' => new external_value(PARAM_TEXT, 'Description of Answer'),
                        'correct' => new external_value(PARAM_BOOL, 'Correctness of Answer'),
                        'explanation' => new external_value(PARAM_TEXT, 'Explanation of Answer'),
                     ]),
                    'Answers'
                ),
            ]),
            'lecturerid' => new external_value(PARAM_INT, 'Lecturer ID'),
            'quizid' => new external_value(PARAM_INT, 'Quiz ID'),
        ]);
    }
```

### execute_returns
The execute_returns method defines the return type of the method.<br>
The definition is done the same way as with execute_parameters see [Link to execute_returns](https://moodledev.io/docs/4.5/apis/subsystems/external/writing-a-service#execute_returns)
Here is an example from the save_question class, here a helper class have been created as the question structure is used in multiple services:
```bash
public static function execute_returns(): external_multiple_structure {
        return new external_multiple_structure(data_structure_helper::get_question_structure(), 'List of questions');
    }
```

## amd/src/repository.js
The repository.js file is where the JavaScript defines the PHP functions that can be called.<br>
Here is an example of a function definition:
```bash
export const saveQuestion = (question, lecturerid, quizid) => fetchMany([
    {
        methodname: 'mod_livequiz_save_question',
        args: {
            question,
            lecturerid,
            quizid
        },
    }
])[0];
```
It is important that the methodname is correct, such that it will consist of the module name in this case mod_livequiz_ and the name of the class in this case save_question.<br>
Thus the only thing to edit is the method name and the corresponding arguments.

## amd/src/JS_file_that_calls_php_function.js
This is the file that will call the function in PHP, it is important to import the function from repository.js.<br>
Once the function is imported it can be called like any other asynchronous function in JavaScript.<br>
Here is an example of the save_question service being called:
```bash
 saveQuestion(savedQuestion, lecturerId, quizId).then((questions) => {
        rerenderSavedQuestionsList(questions, updateEventListeners); // Re-render saved questions list.
        rerenderTakeQuizButton(takeQuizUrl, true); // Re-render take quiz button.
    })
    .catch((error) => window.console.log(error));
```

