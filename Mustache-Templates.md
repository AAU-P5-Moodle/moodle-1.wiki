# [Mustaches own documentation](https://mustache.github.io/)

## Using Mustache in Moodle
Mustache is used to display most of the HTML in Moodle.
Mustache templates are smart as they allow you to write HTML as normal, but you can also include things from the context which is delivered by Moodles PHP files, in our case these files are the files in the classes/output directory. (See how these ties together in: [Pages in the Project](https://github.com/AAU-P5-Moodle/moodle-1/wiki/Pages-in-the-project)).

To understand syntax in Mustache read: [Moodle's documentation for templates](https://moodledev.io/docs/5.0/guides/templates) it gives good examples.

## Syntax quick reference:
Include from context: 
```bash
{{examplevariable}}
```
Include from context: without HTML escaping:
```bash
{{{examplevariable}}}
```
Show if has data: 
```bash
{{#hasdata}} 
    "some HTML shown if variable is set"
{{/hasdata}}
```
Iterate over list:
```bash
{{#listdata}} 
    "some HTML shown for every list item"
{{/listdata}}
```
