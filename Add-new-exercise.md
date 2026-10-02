This page explains how you add new exercises.

## Terminology
![2023-02-22_exercise_hierarchy](https://user-images.githubusercontent.com/46688963/220567718-f6822e87-d5de-4809-aca5-753276223758.png)

* **Exercise**:  Top level element. One exercise can have multiple slides and tasks. 
* **Slide**: Each student only completes tasks on one slide. If an exercise has multiple slides, each student randomly sees one one of the slides and completes the tasks related to it. For example:
   * an exercise has slides 1 and 2. 
   * Student A completes tasks on slide 2. 
   * Student B completes tasks on slide 1. 
   * Student C completes tasks on slide 1. 
* **Task**: Task contains the actual question / assignment that students answer. Tasks take different forms, for example: multiple choice, essay, scale. 

## Adding a new exercise

### 1. Add a new exercise block
How to add blocks: See[Edit lesson pages](https://github.com/rage/secret-project-331/wiki/Edit-lesson-pages)

### 2. Configure exercise
![2023-02-22_exercise_config](https://user-images.githubusercontent.com/46688963/220571235-c2bed915-1a7f-478c-8148-85b5217b1629.png)

* **Exercise name**: Give your exercise a descriptive name. For example, _Definitions of sustainable development_
* **Max points**: Total number of points. If your exercise has two tasks and you set max points to 2, each task is worth 1 point. It is recommended that you award even number of points and avoid half points or fractions. 
* **Limit number of tries** and **Max tries per slide**: Set a limit to how many times a student can attempt a slide. If you do not set a limit, students can attempt the tasks as many times as they like.

### 3. Add slide
Use the __Add slide__ button to add a new slide.

### 4. Add task
Use the __Add task__ button to add a new task. 

### 5. Edit task
* Click the edit task button (shaped like a pencil)
![2023-02-22_edit_task](https://user-images.githubusercontent.com/46688963/220573202-2bea2e8d-d4fd-4fb5-9e46-a38148d20fc3.png)

***

* Write the assignment instructions that are displayed to students. These are general instructions for all questions.
* Select 'Quizzes' to show different exercise types.
![2023-02-22_assignment_select_type](https://user-images.githubusercontent.com/46688963/220574473-4cd27197-12b6-4ecb-9cad-3f9914870352.png)

***
* Select task type. Different types are explained on [this wiki page](https://github.com/rage/secret-project-331/wiki/Exercise-types).

![2023-02-22_add_quiz_item](https://user-images.githubusercontent.com/46688963/220575032-b6d4c49d-eaed-44ac-89f9-e54f506563a0.png)

***
* Remember to save the changes you have made after you have successfully set up the exercise!

### Add feedback messages [optional]
You can add feedback messages that are connected to 
* **individual answer options**, such as option A or 
* **individual quiz items** which means individual questions or 
* **the whole task** that can contain multiple questions. 
It is possible to connect multiple feedback messages to each of the above to deal with different conditions.

#### Messages connected to individual answer options
* **When selecting, after answering**: Displayed to students who select the answer option as soon as they submit their answer.
* **On model solution**: Displayed to students who select the answer option once they get the exercise correct or run out of tries.

![2024-12-12_answer-option-feedback-messages](https://github.com/user-attachments/assets/c1ec801f-9e5c-4ab4-8aad-f7c17e8741a7)

#### Messages connected to a quiz item / question
You can configure these feedback messages under the advanced options in the quiz item settings.
* **After any answer**: Displayed after any answer regardless of whether the submission is correct or incorrect.
* **After a correct answer**: Displayed after submission if student gets full points from the quiz item. 
* **After a partially correct answer**: Displayed after submission if student gets some, but not full points from the quiz item.
* **After an incorrect answer**: Displayed after submission if student gets no points from the quiz item.
* **On the model solution**: Displayed to students who get full points or run out of tries.

#### Messages connected to a task (one or multiple questions)
You can configure these feedback messages under the advanced options in the task settings.
* **After any answer**: Displayed after any answer regardless of whether the submission is correct or incorrect.
* **After a correct answer**: Displayed after submission if student gets full points from the task. 
* **After a partially correct answer**: Displayed after submission if student gets some, but not full points from the task.
* **After an incorrect answer**: Displayed after submission if student gets no points from the task.
* **On the model solution**: Displayed to students who get full points or run out of tries.

![2024-12-12_quiz-item_feedback-messages](https://github.com/user-attachments/assets/42dc09c0-13be-4655-b951-160ad2feb74a)

#### Formatting feedback messages
##### Markdown
You can add formatting to feedback messages. You need to add a markdown tag at the beginning and end of the feedback message. For example: `[markdown]`Your **markdown** formatted message here!`[/markdown]`
* [Guide to basic markdown syntax](https://www.markdownguide.org/)

![2024-12-12_markdown-feedback](https://github.com/user-attachments/assets/4fa776db-4d3b-455e-94ee-ada068ce926f)

##### LaTeX
You can also use LaTeX tags to display, for example, mathematical formula. For example:
* [latex]y = ax^2 + bx + c[/latex]

![2024-12-16_latex-01](https://github.com/user-attachments/assets/1df4f641-8acf-446e-9403-3f2afa12a938)

* [latex]\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}[/latex]

![2024-12-16_latex-03](https://github.com/user-attachments/assets/205b819f-d39f-46db-8ce6-ddf3d7ecbf02)

* [latex]L = -\frac{1}{N} \sum_{i=1}^N \left[ y_i \log(\hat{y}_i) + (1 - y_i) \log(1 - \hat{y}_i) \right][/latex]

![2024-12-16_latex-02](https://github.com/user-attachments/assets/2aad64da-d656-47e4-a2c7-748c23f0d4bd)

## Exercise FAQ

### How can I move an exercise from one page to another
1. Edit the page where the exercise you want to move is located. 
2. Click next to the big title __Exercise__ to highlight the block
3. In the block ribbon, click the three dots symbol.

![2024-12-02_copy_exercise_01](https://github.com/user-attachments/assets/9069fd4b-cdb9-4ae2-a809-c8054e03c196)

4. Edit the page where you want to have the exercise on. 
5. Add a new `paragraph block` to part of the page where you want to have the exercise.
6. Paste the block (Windows: Ctrl+V). 
7. Save changes.
