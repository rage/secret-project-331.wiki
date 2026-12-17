This page explains how conditions for automatic course completions can be configured.

## What are automatic completions?
Automatic completions enable students who complete enough exercises and receive enough points to pass courses automatically. This reduces the need for teacher involvement.

## When to use automatic completions?
Automatic completions are suitable for MOOC course that are graded on the scale **pass-fail**. Course completion can be based on just course exercises, or course exercises and an exam. If your course is graded on the scale 0-5 or want to give the completion manually for some other reason, see this wiki page: [Manual completions](https://github.com/rage/secret-project-331/wiki/Manually-adding-completions)

## Where and how to configure automatic completions
You can configure automatic completions in the editor view, on the Modules tab (see image below).

![2022-12-12_modules_tab](https://user-images.githubusercontent.com/46688963/207035992-699da9e7-7ef1-43fa-a828-ed79ae1c3c45.png)

You set completion requirements for each module separately. Each module consist of a number chapters. Most courses consist of only one module that includes all chapters. 

### Steps

#### 1. Open default module for editing 
Scroll down on the page to find the __default module__. If your course only has one module (and one course code in Sisu), do not create a new module. 

![2025-07-03 edit-default-module](https://github.com/user-attachments/assets/7ff744f8-930c-4a40-b08a-016d0c0ad105)

#### 2. Edit module information 
<img width="1522" height="827" alt="2026-12-17 automatic-completions-01" src="https://github.com/user-attachments/assets/ae382e4c-f490-44e2-83cc-e66b966aabcf" />
<img width="1642" height="971" alt="2026-12-17 automatic-completions-02" src="https://github.com/user-attachments/assets/d8968a84-d53b-4f5e-8655-d45bc40d09df" />

* **Chapters**: The module consists of a number of chapters. Usually all chapters in a MOOC area form a single course with its individual course code in Sisu. 
* **How do students pass?**: Set completions requirements. 
   * Usually `By requirements`, `In the whole module`
   * `Points at least`: Minimum number of points required to pass. For example, points corresponding to 80% of the total points. 
   * `Exercises attempted at least`: Number of exercises students need to attempt. Usually, set close to total number of exercises. 
* **How will the credits be registered in Sisu?**: Use `This platform registers them in Sisu` to use the automatic registration pipeline. 
   * `Course code`: Course code in Sisu
   * `Credits`: Number of credits for the course.
   * `Registration link`: Request a targeted ('kohdennettu') enrollment link for the open university product package from the study coordinator of your degree programme. 

#### 3. Confirm changes

Remember to confirm the changes you have made with check mark in the bottom right corner of the module settings (see image below)

![2025-07-03 default-module-settings_save_highlight](https://github.com/user-attachments/assets/7254403f-88c9-480e-96d3-f92f316ff684)

#### 4. Save changes to modules

Finally, save all changes you have made to modules in the separate dialog.

![2022-12-12_modules_save_changes](https://user-images.githubusercontent.com/46688963/207048417-835bd301-644b-4677-8b0c-a5988089c644.png)

#### 5. Remember to add Congratulations block to the course front page. 

Otherwise students will not know whether they have passed the course or not.

## FAQ - automatic completions
### Q: What settings allow completions to be automatically granted based on an exam on the MOOC platfrom?
All of these settings must be turned on:
* A) In course modules settings (Edit course material -> Modules tab -> Edit module): `requires completing an exam`
* B) In course modules settings: `Enable automatic completion`
* C) In exam settings: Exam must be linked to the course ([How to link an exam to a course](https://github.com/rage/secret-project-331/wiki/Exams-%E2%80%90-Create-and-configure#add-a-link-to-the-exam-in-your-course-material))

Currently, this setting **does not** affect automatic completions:
* D) In exam settings: `related courses can be completed automatically`

Q: If a student has enough points to pass the course but one or multiple exercise submissions have been moved to manual review, can they still get an automatic completion? 
A: No, the default setting for all courses prevents students from receiving an automatic completion from the course until the teacher reviews the answer(s) if an answer has been A) flagged enough times or B) been moved to manual review because of low peer review ratings. This applies even if the student would otherwise meet the criteria for passing the course.

Q: Where can I easily check the total number of exercises and points available on the course to help me set the points threshold and exercises attempted threshold?  
A: The easiest way to check is to view the course front page in student view. In the course progress visualization you will see how many points are available for the course in total and how many exercises there are. 

