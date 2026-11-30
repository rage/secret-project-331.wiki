# Manually adding completions

## What are manual completions
In MOOC platform, a teacher manually marks the course as completed and gives a grade to a student. After this the student can register their completion to the study register. Manual completions are useful for courses that graded on the scale of 0-5. 

## How to add completions manually

1. Go to the manage course interface.
2. Select the __course instances__ tab.
3. Select __Completions__ tab. 
4. In the __Course instance__ dropdown menu, select __default instance__. 
5. Click the button __Manually add completions__

<img width="1346" height="917" alt="2026-11-30 manually-add-completions" src="https://github.com/user-attachments/assets/e823d857-fb84-48d1-b200-c4a6948a087f" />

6. Select the course module (usually __default module__)
7. Fill the form. Be sure to include the header row as instructed on the page. 
7. Press the __check__ button
8. Review the completions the system is going to add
9. Press the __submit__ button

<img width="1733" height="966" alt="2026-11-30 add-completions-manually 02" src="https://github.com/user-attachments/assets/bab22f25-2e24-4795-bbc0-f3f32a3eacab" />

* Where to find the `user id`? Click on the student's name in the list below. In the popup that opens, you can find the `user id`. 

Also, make sure that the course page has the **congratulations** block. 

## Example inputs to the completion data field:

Adds a passing completion to the given user, using the completion date from the completion date field: 
```
user_id
00000000-0000-0000-0000-000000000000
00000000-0000-0000-0000-000000000001
00000000-0000-0000-0000-000000000002
```

Adds a completion with a grade to the given user, using the completion date from the completion date field: 
```
user_id,grade
00000000-0000-0000-0000-000000000000,3
00000000-0000-0000-0000-000000000001,1
00000000-0000-0000-0000-000000000002,5
00000000-0000-0000-0000-000000000003,4
```

Adds a completion with a grade to the given user, using a customized completion date for each user
```
user_id,grade,completion_date
00000000-0000-0000-0000-000000000000,3,2022-10-12
00000000-0000-0000-0000-000000000001,5,2023-02-10T15:21:03.000Z
```

## What happens after a student has received a completion
Student that has received a completion will see a congratulations message (on green background) on the course front page. The congratulations message includes the course grade and button to register their completion. This button takes the student to the Open University enrollment system. After the student has completed the course enrollment, credits will be registered to Sisu. 


