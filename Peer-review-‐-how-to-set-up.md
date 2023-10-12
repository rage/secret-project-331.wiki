This page describes how peer reviews can be set up for exercises. Peer review is a useful alternative grading method to automatic or teacher grading. 

## What is a peer review
In the peer review process, students grade other students answers to the same question they have answered themselves. The grading is based on peer review questions defined by the teacher. Peer review is a useful alternative grading method to automatic or teacher grading. 

## How to set up a peer review exercise
1. Add a new exercise. See [Add new exercise wiki page](https://github.com/rage/secret-project-331/wiki/Add-new-exercise) for detailed instructions
2. Configure peer review 

![2023-10-12_peer-review_setup](https://github.com/rage/secret-project-331/assets/46688963/6a818247-548e-42b4-9075-6166164ea6f1)

* **Add peer review**: toggle peer review on / off. 
* **Use course default peer review config**: 
   * On: the exercise uses the shared courses default peer review settings. This is useful if all peer reviews follow the same format, for example students always answer the same set of questions.
   * Off: the peer review settings only apply to this particular question. This is useful if the peer review questions only apply to this one question. 
* **Peer reviews to receive**: This number determines how many peer reviews the student needs to receive for their answer before they can receive points for the exercise task. 
* **Peer reviews to give**: This number determines how many submissions by other students the student needs to grade before they can receive points from the exercise task. (This number needs to be higher than the _peer reviews to receive_ to make sure that every students receives enough peer reviews, taking into account that some students may drop out of the course and not submit peer reviews).
* **Peer review accepting strategy**:
   * **Automatically accept or reject by average**: 
   * **Automatically accept or manual review by average**: 
   * **Manual review everything**: 
* **Peer review accepting threshold**: 

## Peer review flow - from a student point of view
1. Student A submits an answer to an exercise. The answer is usually a text of a certain length. 
2. Student A starts the peer review process, they are randomly assigned another students submission to peer review. For example, students B and X.
3. Student A reviews student B's answer - usually by answering likert-scale questions. 
4. Student A reviews student X's answer. 
5. Student A waits until they have enough peer reviews from other students. 
6. Student A receives points for the exercise based on the `Peer review accepting strategy`.



