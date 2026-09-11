This page explains the different exercise types available. More exercise types will be added over time.

## Multiple choice

### Multiple choice
![2023-01-11_multiple-choice_exercise](https://user-images.githubusercontent.com/46688963/211811696-0270412a-eb72-41d9-a347-a45782ec35d2.png)

* **What**: Student selects one or multiple answer options from a list provided by the course staff.
* **When to use**: This exercise type is popular on MOOC courses as the assessment of submissions can be done automatically by the system. A simple way of checking whether the student has understood what was they have read.
* **Tip**: 
You can
   * define whether only one or several answer options are correct. 
   * adjust grading: For example, you can give points only for submissions where the student has selected every correct answer option. Or you can reduce points for each wrong answer option selected.
   * create questions where all answer combinations are considered correct - this allows you to create questions that the student answers based on their own experience. 
   * create success and failure message specific to each answer option. This way you can give students immediate feedback based on their answer. 
   * randomize the order the answer options are shown to each student. 

*** 

### Multiple choice with dropdown
![2023-01-11_multiple_choice_dropdown_exercise](https://user-images.githubusercontent.com/46688963/211818001-36cbf1c0-7a34-4377-8612-3795441b03d4.png)

* **What**: Similar to multiple choice, but student selects their answer through a dropdown menu. 
* **When to use**: This exercise type is not as versatile as the other multiple-choice exercise. It can be useful in exercises where the list of answers is long and would take up a lot of space, and the answer options are short. Only allows the student to select one answer option.

*** 

### Dragging
![2024-09-03_dragging](https://github.com/user-attachments/assets/30dd21d5-bed7-4f4a-880c-6399ed61951d)

* **What**: Students select the correct answer option to fill a blank from a dropdown menu. Each answer option can only be selected once.
* **When to use**: This exercise type is useful for language learning and studying terms related to a certain topic or field, for example.  
* **How to use**: each option can include one or multiple blanks. Mark the correct answer with brackets to create a blank, for example `[ran]`. Fake options are added through separate inputs. 

![2024-03-09_dragging-how-to-edit](https://github.com/user-attachments/assets/d7f36a7d-82a8-407c-836f-12e15b43788a)

***

### Select n
![2022-01-11_select_n_exercise](https://user-images.githubusercontent.com/46688963/211822130-13c6d5b6-8372-42ee-b934-96836f47436e.png)

* **What**: Students need to select a preset number of answer options. Students cannot submit their answer before they have selected the required number of answer options. 
* **When to use**: This exercise type is useful in the specific case where you want the students to always select a predefined number of answer options. 

## Input

### Essay
![2023-01-11_essay_exercise](https://user-images.githubusercontent.com/46688963/211805673-4c2339f8-cb92-4a22-a396-5717f36083f8.png)

* **What**: Student writes a text of a certain length. You can set the minimum and maximum length of the answer while creating the exercise.
* **When to use**: This exercise type works well for questions where students are meant to reflect or give opinions on a certain topic. 
* **Tip**: You can make students evaluate each other's answers through the peer-review feature. For example, you can provide statements ('Was the answer well argumented') and make students select a value on a scale from 1 to 5 (Full disagree - fully agree). The feature is enabled and configured in the exercise settings when you create an exercise.

#### Questions related to the essay exercise type
* **Q**: Is it possible to set up the exercise so that the student receives points as soon as they submit a solution - without the solution being reviewed by self, peers or the teacher?
* **A**: Yes. As long as self review or peer review is not enabled, the student receives points as soon as they have submitted a solution.

* **Q**: Suggested / example solutions: Is it possible to show students a suggested solution after they submit their answer?
* **A**: Yes. When editing a task, go to: `Advanced options` -> `submit message` -> enter text. This text is displayed to the student as soon they submit an answer. Please keep in mind that it is likely that the suggested solution might spread online, so you can for example simply create a short summary (or outline in bullet points) of what the answer should contain and how it should be formatted. 

***

### Typing
![2024-09-03_typing](https://github.com/user-attachments/assets/ea195e68-1cac-48fd-a1de-89acec707e22)

* **What**: Students type the correct answer option to fill a blank in the text. Answers can be checked case sensitively, or case insensitively (ignoring capitalization). 
* **When to use**: This exercise type is useful for language learning and studying terms related to a certain topic or field, for example.  
* **How to use**: each option can include one or multiple blanks. Mark the correct answer with brackets to create a blank, for example `[ran]`.

***

### Closed-ended question
![2023-01-11_close-ended_exercise](https://user-images.githubusercontent.com/46688963/211778751-0fcc046e-a014-477c-b8d9-f8cf7fa767dc.png)

* **What**: Student writes an answer that is a specific, predefined string of characters. The format of the answer is validated with regex (regular expression). Student cannot submit answers that do not meet the correct format. For example, if the regex demands numeral, the student cannot submit an answer consisting of non-numeral characters.
* **When to use**: When you want the student to submit a short written answer. For example a single word or number.
* **How-to**: [Python's regex tutorial](https://docs.python.org/3/howto/regex.html)
* **Tip**: Try out [regex101](https://regex101.com/) to formulate and test your regex rules.

#### Questions related to close-ended question exercise type

* **Q**: Does this exercise type work if the lenght of the solution is multiple words? 
* **A**: Yes. It is possible, but you need to take care to format the regex rules correctly. It is possible to set up the exercise so that students are unable to submit answers that contain too few or too many words. 
* Example regex for multiple word answer:
   * Format regular expression: ^[a-zA-Z0-9_]+\s+[a-zA-Z0-9_]+$
   * Validity regular expression: ^(first|First)\s+second$

Q: 3. lyhytvastaus: miten toimii jos oikea vastaus on useamman sanan mittainen?
A: On mahdollista, mutta täytyy pitää huolta että regex-sääntö, joka tarkistaa että hyväksytäänkö vastaus muotoillaan oikein. Voidaan esimerkiksi säätää tehtävä niin, että opiskelija ei pysty edes lähettäämään vastausta jos siinä on liian vähän tai paljon sanoja. 
Format regular expression: ^[a-zA-Z0-9_]+\s+[a-zA-Z0-9_]+$
Validity regular expression: ^(first|First)\s+second$
  

#### How to set up
* Currently, always select _Regex_ as grading strategy (this instruction will change once the block is updated)
* **format regular expression* = Prevents student from submitting an answer that where the format is incorrect. For example, if the student is asked to submit a single character answer, the format regular expression check prevents students from submitting answers longer than one character. 
* **validity regular expression* = checks whether the student's submission matches the correct answer. For example, if the student is asked to submit a single character answer, and the correct answer is 'w' or 'W', the validity regular expression checks if students answer is correct and worth a point. 

Example
* Exercise: in Python, which **character** do you have to pass as an argument to the function `open` if you want to open the file for writing and want the whole file content to be overwritten.
* **format regular expression* = `^[a-z]{1}` This rule should prevent the student from entering anything longer than 1 character and that the character should be from the Latin alphabet, not a numeral or symbol.  The character should also be lower case. 
* **validity regular expression* = `^[w]{1}` This rule should check if the student's submission is the character we are looking for, in this example case 'w'

## File

### Files

* **What**: Students submit a file or multiple files. The teacher can specify the file type (text, audio, etc.) categories accepted.
* **When to use**: This is the only exercise type that will allow students to submit files, which allows 
* **How to use**: Find the exercise type under it's own heading `Files` (**not** under `Quizzes`). In the next view, specify which kinds of files you want students to be able to submit.

<img width="1092" height="630" alt="2026-09-11 add files exercise" src="https://github.com/user-attachments/assets/552bc8fa-d112-4abc-99e4-8fdfc5226852" />

<img width="1373" height="787" alt="2026-09-11 file exercise specify file types" src="https://github.com/user-attachments/assets/6864bc26-948a-43d6-be9d-e12df0022048" />

## Specialized

### Highlighting
![2024-09-03_highlighting](https://github.com/user-attachments/assets/34d93294-1ccc-4b28-a97e-965948df035c)

* **What**: Students click on words or phrases in a text to highlight them. 
* **When to use**: This exercise type is useful for language learning and finding key information in a text, for example.  
* **How to use**: The text can include multiple blanks. Mark the correct answer with brackets to create a blank, for example `[ran]`.

***

### Scale
![2023-01-11_scale_exercise](https://user-images.githubusercontent.com/46688963/211820441-11cfa20f-fe14-436f-aeac-f342123a9dc0.png)

* **What**: Students select an answer on a numeric scale. 
* **When to use**: This exercise type is useful in collecting student opinions in quantifiable format. There are no correct or incorrect answers.
* **Tip**: Values from 1 to 5 are commonly used in surveys. Be sure to clarify each value of the scale to students.

***

### Matrix
![2023-01-11_matrix_exercise](https://user-images.githubusercontent.com/46688963/211808409-09f93c05-d8a3-41fe-9e0b-c1427108dd72.png)

* **What**: Student submits their answer to a question in the form a matrix: an arrangement of numbers into rows and columns.
* **When to use**: This exercise type is best suited for math courses dealing with matrices.

***

### Timeline
![2023-01-11_timeline_exercise](https://user-images.githubusercontent.com/46688963/211822794-3fdcf727-e44d-49d3-a768-1b37015c4083.png)

* **What**: Student matches each year on the timeline with an event associated with the year.
* **When to use**: This exercise type is helpful in visualizing and making students actively think of the order of events presented in your material.