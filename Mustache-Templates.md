# Using Mustache in Moodle
Mustache is used to display most of the HTML in Moodle.
Mustache templates allow you to write HTML as normal.<br>
Mustache templates are reusable, such that the same template can be imported in other templates, and the templates can also include things from the context which is delivered by Moodles PHP files, in our case these files are the files in the classes/output directory. (See how these ties together in: [Pages in the Project](https://github.com/AAU-P5-Moodle/moodle-1/wiki/Pages-in-the-project)).<br>

### To understand syntax in Mustache read: [Moodle's documentation for templates](https://moodledev.io/docs/5.0/guides/templates) it gives good examples.

### [Mustaches own documentation](https://mustache.github.io/)

## Most used syntax in the project:
**Include from context:**
```bash
{{examplevariable}}
```
**Include from context: without HTML escaping:**
```bash
{{{examplevariable}}}
```
**Show if variable set:**
```bash
{{#hasdata}} 
    "some HTML shown if variable is set"
{{/hasdata}}
```
**Show if variable not set**
```
{{^hasdata}}
    "some HTML that is shown if variable is not set"
{{/hasdata}}
```
**Iterate over list:**
```bash
{{#listdata}} 
    "some HTML shown for every list item"
{{/listdata}}
```
**Commenting:**
```bash
{{! This is a comment and will not be present in the rendered result. }}
```
**Including Javescript:**
```bash
{{#js}}
    require(['mod_livequiz/create_question'], (module) => module.init({{quizid}}, {{lecturerid}}, "{{{url}}}" ));
{{/js}}
```

