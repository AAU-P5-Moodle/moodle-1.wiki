
![image](https://github.com/user-attachments/assets/d6ba04c3-a57a-4911-977c-9b86dbef8492)

Course er et standard moodle table

Contains (course-livequiz) er relationship table’et mellem Course og Livequiz
Relationen er many-to-one, med ‘one’ værende kurset. Da et kursus kan have samtlige livequiz’, men en livequiz kan kun være tilknyttet et kursus

Livequiz har følgende parametre: id, name, course, intro, introformat, timecreated, timemodified

Created by (livequiz-lecturer) er relationship mellem lecturer og livequiz, og er many-to-one, da en lecturer godt kan oprette samtlige livequiz’, men en livequiz kan kun være oprettet af en lecturer

Lecturer refererer til den user der laver en quiz/question. I praksis bruges der en standard moodle-table ved navn “mdl_user”.

Question er spørgsmålene der tilhører en quiz. De har parametrene: id, title, description, timelimit og explanation. Explanation giver mulighed for at give en forklaring til hele spørgsmålet, hvis man hellere vil det end at give forklaringer til hver svarmulighed. 

Consists of (livequiz-question) relationship mellem question og livequiz, og er many to one, da en livequiz kan have mange spørgsmål, men et spørgsmål kan kun være tilknyttet en livequiz.
I tilfælde af ‘genbrugte’ spørgsmål, vil der blot blive brugt duplicates

Created by (question-lecturer) relationship mellem question og lecturer. Dette er many-to-one, da en lecturer kan oprette samtlige spørgsmål, men et spørgsmål kan kun være oprettet af en lecturer


Participates (livequiz-students) relationship mellem livequiz og students. Dette er many-to-many, da students kan deltage i samtlige live quiz', og live quiz' kan have mange students

Students er studerende fra det standard moodle-table “mdl_user”.

Chooses er et relationship imellem: students, answers or participates
Her vil hvert svar en student foretager sig blive opbevaret, med det tilhørende participationid, for at kunne skelne mellem students’ svar, og deres participation (til for at kunne kende et quiz run fra et andet)

Answer er svarmuligheder til et spørgsmål. Den har parametrene: id, correct, explanation og description. Explanation kan bruges til at give forklaringer til hver mulighed.

Contains (question-answer) relationship mellem answer og qeustion. Dette relationship er many to one, da et question kan have samtlige svar, men et svar kan kun være tilknyttet et question


