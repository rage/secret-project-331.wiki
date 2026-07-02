This page describes how peer reviews can be set up for exercises. Peer review is a useful alternative grading method to automatic or teacher grading. 

## What is a peer review
In the peer review process, students grade other students answers to the same question they have answered themselves. The grading is based on peer review questions defined by the teacher. Peer review is a useful alternative grading method to automatic or teacher grading. 

## How to set up a peer review exercise
### 1. Add a new exercise. 
See [Add new exercise wiki page](https://github.com/rage/secret-project-331/wiki/Add-new-exercise) for detailed instructions

### 2. Configure peer review 

![2024-05-15_peer-review_01](https://github.com/rage/secret-project-331/assets/46688963/28ea3db3-a0f1-4327-90ec-eada5f7da510)
![2024-05-15_peer-review_02](https://github.com/rage/secret-project-331/assets/46688963/d0122793-cfba-4dd1-a65a-21588572bd67)

* **Add peer review**: toggle peer review on / off. 
* **Add self review**: If enabled: Once student has submitted the required number of peer reviews, they will review their own exercise submission using the peer-review questions. Self-review does not affect the points the student receives from the exercise. 
* **Use course default peer review config**: 
   * On: the exercise uses the shared courses default peer review settings. This is useful if all peer reviews follow the same format, for example students always answer the same set of questions.
   * Off: the peer review settings only apply to this particular question. This is useful if the peer review questions only apply to this one question. 
* **Peer reviews to receive**: This number determines how many peer reviews the student needs to receive for their answer before they can receive points for the exercise task. 
* **Peer reviews to give**: This number determines how many submissions by other students the student needs to grade before they can receive points from the exercise task. (This number needs to be higher than the _peer reviews to receive_ to make sure that every students receives enough peer reviews, taking into account that some students may drop out of the course and not submit peer reviews).
* **Peer review accepting strategy**:
   * A **Automatically accept or reject by average**: 
      * PASS: If the average score of the likert scale questions that the student receives is above the peer review accepting threshold: student receives full points for the exercise. 
      * FAIL: If the average score is below the threshold: student automatically receives 0 points.
   * B **Automatically accept or manual review by average**:
      * PASS:  If the average score of the likert scale questions that the student receives is above the peer review accepting threshold: student receives full points for the exercise. 
      * FAIL: The answer will be moved to the answer requiring attention section, where the course staff grades the answer. Student does NOT receive points automatically. 
   * C **Manual review everything**: All answers are moved to the answer requiring attention section after they have received enough peer reviews.
* **Points are all or nothing**: See section of this page called _Points: All or nothing and weighted questions_
* **Peer review accepting threshold**: Students either pass or fail the exercise based on the average of grades they receive from the Likert scale type peer review questions. If the average is above the threshold, the student completes the exercise successfully and get points (if accepting strategy is A or B). If the average is below the threshold: student does not receive points (accepting strategy A) or the answer will be moved to the answer requiring attention section, where the course staff grades the answer (accepting strategy B). NOTE: This setting does not apply to accepting strategy C. 

**Example**: If student A receives these scores:
* Peer review question 1 (likert scale): 3 (from student C), 5 (from student Y): Average 4
* Peer review question 2 (likert scale): 2 (from student C), 4 (from student y): Average 3
* TOTAL AVERAGE: 3.5
* RESULT: 3.5 > 2.1 (Peer review accepting threshold set for the exercise task), which means that Student A's answer is passes the check and receives points. 

### 3. Add peer review questions
![2024-05-15_peer-review-questions](https://github.com/rage/secret-project-331/assets/46688963/eef4d1af-9eb1-4b02-a680-519379538410)

* **Add peer review question** button: Adds a new peer review question
* **Peer review question type** dropdown: Select question type (likert scale, essay). Likert scale questions are required if you want to use automatic scoring for the exercise task.
* **Peer review question**: This text is shown to students when they peer review other students answers. Should include the criteria for grading the answer. 
* **Answer required**: Determines whether an answer must be given or not.

## Points: All or nothing and weighted questions
* Points are all or nothing is **enabled**: On the platform, the default scoring for peer review exercises is that the students either receive full points for the exercise or no points. 
* Points are all or nothing is **disabled**: If you disable the all or nothing scoring option, you can set weights to peer review questions. The number of points students can receive in this case varies anywhere between the full points and no points at all (instead of just the options of no points or max points). 

### Set up weighted questions
1. Uncheck the _Points are all or nothing_ option in the exercise settings

![2024-01-11_all_or_nothing](https://github.com/rage/secret-project-331/assets/46688963/ab20cda2-f992-4d1a-8c0a-0fa97fa0c995)

2. Set the weight for each likert scale type peer review question. The weight is a value between 0 and 1. The total weights for likert scale type peer review questions should add up to 1. For example: 
* Q1: weight: 0,3 
* Q2: weight: 0,2
* Q3: weight: 0,5
*TOTAL = 1.0 (0,3 + 0,2 + 0,5)

![2024-01-11_peer-review-question-weight](https://github.com/rage/secret-project-331/assets/46688963/f3098ddb-0bc9-40a1-b009-cb3efbe7f0ca)

3. Save your changes. 

### Formula for determining points when _Points are all or nothing is disabled_
Student B evaluates student A's submission.

The likert values that Student A receives from student B are multiplied by the weight of the question.
Peer review Q1: 5 (likert-value, 1-5) x 0.25 (weight of the question) = 1.25
Peer review Q2: 4 x 0.25 = 1
Peer review Q3: 5 x 0.25 = 1.25
Peer review Q4: 5 x 0.25 = 1.25

Values are added together
values added together 1.25 + 1 + 1.25 + 1.25 = 4.75

Calculate average of total values received from all students doing the peer review:
4.75 (Student B ) + 3.25 (student C) + 3.25 (Student X) = 11.25
11.25 (total value) / 3 (number of students who have peer reviewed the essay) = 3.75

Convert the total value received from students into percentage
3.75 (average from all students) / 5 (number of possible likert values) = 0.75 (or 75%) (percentage on likert scale)

Multiple percentage with the maximum number of points available for the exercise:
0.75 (percentage on likert scale) x 4 (max points) = 3 points

Student A would receive 3 out of 4 points for the submission to the exercise.

## Peer review flow - from a student point of view
1. Student A submits an answer to an exercise. The answer is usually a text of a certain length. 
2. Student A starts the peer review process, they are randomly assigned another students submission to peer review. For example, students B and X.
3. Student A reviews student B's answer - usually by answering likert-scale questions. 
4. Student A reviews student X's answer. 
5. Student A waits until they have enough peer reviews from other students. 
6. Student A receives points for the exercise based on the `Peer review accepting strategy`.

## Tip: Add example answers for students to peer review
We recommend that you and other course staff submit sample answers to peer review exercises. The number of sample answer should be the number of minimum peer reviews to give. This way students who are first to complete the exercises have answers to peer review immediately after they have submitted their own answers and do not have to wait for answers by other students. The sample answers do not need to be perfect or ideal answers, but instead something similar to what students might submit. 

## Special cases
* **Not enough peer reviews received**: If the student does not receive enough peer reviews for their answer: The answer will be automatically moved answers requiring attention category (in other words, to be graded by the teacher) after **21 days (3 weeks)**.
* **Teacher does not grade in time**: If the teacher does not grade an answer in the answers requiring attention category within **90 days (3 months)**, student will automatically receive full points for the answer.

## Reporting answers
Students can report an answer they have been assigned to peer review as spam, harmful or AI-generated. In the view where they assess the answer submitted by another student, there is a _Report_ button. Clicking this button the answer can select a category and write an explanation (optional). If the submission is reported enough times, the submission will be removed from the peer review queue and moved to be manually reviewed by the teacher. The threshold of number of reports required can be configured in course settings (Course admin view -> Overview tab -> Edit button -> `Threshold to move flagged answer to manual review`). 


## Questions and answers:
* **Q**: When does a submission start to receive peer reviews? 
   * **A**: As soon as the student has submitted their answer.

* **Q**: When are the points for a submission calculated? 
   * **A**: The points are calculated after the student has submitted the number of peer reviews required by the exercise.

* **Q**: Do all received peer reviews affect the points the student receives for their exercise submission? 
   * **A**: No, only the peer reviews received until the required number of peer reviews to receive is met. For example, if peer reviews to receive 
   is set to 3, the points the student receives for the exercise are based on the first three received peer reviews. Additional peer reviews do not 
   matter.

* **Q**: Is it possible to set a **minimum peer review length**?
   * **A**: No. Currently it is not possible to set a minimum length for peer reviews. You can instruct the students to write a peer review of a certain 
   length but this cannot be programmatically checked by the platform. 

* **Q**: If an answer is moved to the 'answers requiring attention' category, can they still be reviewed by other students or does the teacher necessarily need to review the answer. 
No, the answer is removed from the peer review answer pool and has to be reviewed by the teacher. 