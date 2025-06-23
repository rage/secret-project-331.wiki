This page explains the general flow of creating / editing content on lesson pages.

Before you can edit lesson pages, you need to create them: See instructions on the [Add chapter and lesson pages](https://github.com/rage/secret-project-331/wiki/Add-chapters-and-lesson-pages).

## General
* Lesson pages consist of content **blocks**, such as headings, text, images and exercises. 

![2023-02-07_blocks_demo_edit2](https://user-images.githubusercontent.com/46688963/217238027-4eb2784c-9bf5-4122-a5ac-46e2095ea939.png)

***

* To see a list of all available blocks: In the bottom right corner of the screen, in the _Toggle view_ menu, select _Add block / All available blocks_.  

![2023-02-07_all_available_blocks](https://user-images.githubusercontent.com/46688963/217230881-398cb59b-b8ac-4ee3-8c4a-e7dce990229b.png)

## Frequently used blocks
The following blocks are often used to create course materials:
* **Heading**: Add headings to your page. Use [heading sizes](https://www.w3schools.com/tags/tag_hn.asp) consistently: Start with the largest and use smaller ones for subheadings hierarchically.
* **Paragraph**: Add paragraphs of text to your page. You can change the style of the text (italic, bold) or insert hyperlinks through the tool ribbon.
* **Image**: Add images to your page. See [Image guidelines wiki page](https://github.com/rage/secret-project-331/wiki/Image-guidelines) for guidelines.
* **Exercise**: Add exercises to your page. See [Exercise types wiki page](https://github.com/rage/secret-project-331/wiki/Exercise-types) for a list of different exercise types.
* **Youtube** or **Vimeo** block: Embed videos to your page.
* **Learning Objective Section**: Add a list of learning objectives for each content page.

## Adding blocks
There a few different ways to add blocks:
### Add block button. 

![2023-02-07_add_block_button](https://user-images.githubusercontent.com/46688963/217232813-bc5d834f-ebfc-45ab-b54a-a71f25027439.png)

***

### Through an existing block
1. Highlight an existing block by clicking it
2. Click on the "..." icon and select _Insert before_ or _Insert after_

![2023-02-07_insert_block](https://user-images.githubusercontent.com/46688963/217233964-ec87344f-2f5f-4796-a2b3-dac325e3a8b8.png)

## Rearranging blocks
1. Click a block to highlight it. 
2. In the tool ribbon, 
* use the up and down arrows to move a block one step up or down, OR
* use the dotted icon to drag and drop the block.

![2023-02-07_move_block](https://user-images.githubusercontent.com/46688963/217235515-fe47e096-5b47-4b5c-9510-480899a8599b.png)

## Deleting blocks
1. Click a block to highlight it.
2. Click on the "..." icon and select _Remove_

![2023-02-07_remove_block_edit](https://user-images.githubusercontent.com/46688963/217237034-63da83c3-e03b-4987-9657-cec3fcc019bd.png)

## Save or discard changes
* To save changes you have made to a page: Click on the _Save_ button in the bottom right corner.
* To discard changes you have made after the previous save: Click the _Reset_ button in the bottom right corner.

![2023-02-07_save_or_discard_changes](https://user-images.githubusercontent.com/46688963/217239134-403d1344-211e-4d0d-81c8-7136f7db9bf6.png)

***

## Advanced

### Add a link to specific block within the course material
The HTML anchor tag is currently not supported. However, there is a way to add a link to any specific block in the course material. 
1. Edit the page that contains the block you want to link to. 
2. Scroll to the bottom of the page and click on the _debug view_ button (looks like a bug). 
3. In the debug window, find the block you want to link to. Copy the the `ClientId`of the block. 
4. Create the link: `[page address in student view]#[ClientId of the block]`. For example: `https://courses.mooc.fi/org/uh-cs/courses/computational-affective-modelling/chapter-15/an-equation-to-compute-frustration#7824cd05-af79-448d-a73e-4735d4def0f8`
