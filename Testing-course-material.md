This page explains how course material and exercises can be tested and piloted before course launch. 

There are a few ways in which course material can be tested while it is still in draft mode and not available to the public.

## Course material creators
As a course material creator, you can view all course material pages in student view. This means that you see the material exactly as a student would see the page and you can answer all exercises. 

### How to reset exercises
You can remove exercise submissions and reset exercise points. 
1. go to _overview_ tab in admin mode. 
2. Scroll down until you see buttons 
* **reset my own progress on the course**: Remove all exercise submissions that you have done and reset your points on the course.
* **reset progress for all students on the course (works only on draft courses)**: Remove all exercise submissions by **all** users. This only works on courses that are in draft mode.

![2024-04-16_reset-buttons](https://github.com/rage/secret-project-331/assets/46688963/0ae403ab-69ad-41e8-a4a6-96dd1135b814)

## Group of students or other testers

### Option 1: Give individual access to each tester

While the course is draft mode, students cannot access the course material. Here's how you can enable a group of students or other testers to test the course material before it is opened to the public.
1. Ask testers to create a user account and log into the platform once. Steps are listed under the heading __Register as user__ on the [Get Started wiki page](https://github.com/rage/secret-project-331/wiki/Get-started).
2. After a tester has completed the steps above, go to _Permissions_ tab in admin mode. 
3. Enter tester email address and select the _material viewer_ role and click _add user_ button. 

![2024-04-16_add-material-viewer](https://github.com/rage/secret-project-331/assets/46688963/a357c370-8e43-4e14-a1cd-52d2cb9da9ae)

After this, the tester can view course material pages and complete exercises even if the course is in draft mode. With the _material viewer_ role, the testers cannot access the admin mode and therefore the role is ideal for testing. You can send the users the link to the course front page.

### Option 2: Make course available through link

To avoid administrative work of option 1, you can also make the course material available as an unlisted course:
* An unlisted course is not visible in courses.mooc.fi navigation.
* Anyone with a link to the course can view the course material and complete exercises. Users still need to create a user account. 

How to make a course 'unlisted'
1. Go to __Overview__-tab in the admin view. 
2. Click __Edit__ button.
3. Uncheck __Draft__
4. Check __Unlisted__
5. Save changes

![2024-09-11_unlisted_course](https://github.com/user-attachments/assets/1a3ba8b8-d979-489b-9050-9795e4f13774)

## Restrict access to individual chapter

1. Go to __Pages__-tab
2. Click three dots next to chapter heading.
3. Select __Edit__

![2024-04-26_edit_chapter](https://github.com/rage/secret-project-331/assets/46688963/c1c1f0a3-6457-4020-a00f-0844da669c1e)

4. Set **Opens at** date into the future. 
5. Confirm changes with the Update button.

![2024-04-26_set-opens-at](https://github.com/rage/secret-project-331/assets/46688963/ff7e7208-374d-49f3-8472-f9fa9881d2ab)

## How to preview pages in a chapter that is not open to students yet?
You might be working on a course where some chapters (for example chapters 1-3) are open to students already, but you are still editing a chapter (for example, chapter 4) and have set the chapter to open in the future (through the chapter `Opens at` setting). This is how you can preview the pages in student view even if direct navigation to the chapter is locked: 
1. In admin view, go to _Pages_ tab
2. Scroll down until you reach the chapter that is set to open in the future. 
3. Edit chapter front page. 
4. In the view where you edit the page, select _Open saved page in a new tab_ (bottom right corner)
5. Now you are previewing the chapter front page. From the _Pages in this chapter_ list you can click on any page that you would like to view. You can for example open each page into a new tab. 

### Troubleshoot
![2024-04-16_error_has-not-logged-in](https://github.com/rage/secret-project-331/assets/46688963/4bc98764-8c65-4fea-8c1d-6c0863bef2dd)

If you are unable to add user and see a message similar to the image above, make sure that
* the tester has created a MOOC.fi user account
* the tester has logged into the courses.mooc.fi platform once
* you are trying to add the tester with the correct email address (the one that they have used to register for the platform. 
