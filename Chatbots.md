# Course chatbots

## Enabling chatbots
If you want to use chatbots on your course, contact the MOOC Center staff who can enable them for you. If chatbots are enabled on the course, the chatbot settings can be found by clicking the 'Other' tab.

<img width="847" height="280" alt="Chatbot settings in the course settings" src="https://github.com/user-attachments/assets/3ac68a82-9f57-4448-9a31-32fe301b2a46" />

Here you can manage the chatbots that exist for the course.

<details>
<summary>
Instructions for MOOC Center staff only.
</summary>

To be able to use a chatbot on a course, it has to be enabled in the course settings ("Manage course" page) via the Edit button. To enable, check the box that says "Can enable chatbot".
<img width="1283" height="535" alt="Edit button in the course settings" src="https://github.com/user-attachments/assets/63b201dc-d90f-418e-ba27-09bff58ae06c" />
</details>



## Creating and customizing a chatbot
You can create a chatbot by clicking the "Create a chatbot" button. After filling in the name, you can customize it. 

### Chatbot settings
#### Basic settings
- **Prompt**: The prompt/instructions given to the chatbot. Not visible to students.
- **Initial message**: The first thing that the chatbot will say to the student when opening a new conversation.
- **Enabled to students**: If this box is not checked, this chatbot will not be shown in the course material and students can't use it. 
- **Hide citations**: If this box is not checked, the chatbot's information sources will be displayed as informal citations in the chat messages. The chatbot can cite material if "Azure search" is enabled (see below).
#### Advanced settings
- **Token** settings: A token is an unit of text (like a letter). Chatbot usage is measured with tokens. You can control how much the students use the chatbot and set a maximum length for a single chatbot response.
- **Presence penalty**: Setting a high value here will make it more likely that the chatbot will talk about new topics and won't repeat what it has already said. A low value will make it more likely that the chatbot will stay on topic.
- **Frequency penalty**: A high value will make it less likely that the chatbot will repeat the exact same words/sentences.
- **Temperature**: A high value will make the chatbot's answers more random or novel, and lower values will make them more on-topic and deterministic (get nearly the same answer when using the same question).
- **Top p**: Essentially the same as temperature, but using different methods. It's recommended that you don't set both temperature and top p at the same time.
- **Azure search**: This setting allows the chatbot to process or "read" the course material pages and reference it when forming a reply. If citations are enabled, the chatbot can also cite the course material.
- **Semantic reranking**: This setting can improve the relevance of the material pages that the chatbot processes and references when generating a reply.

### Default chatbots
The course can have one default chatbot. When a chatbot is set as the 'default', it will appear in the lower right corner of course material pages as a button, which opens a chat box.

<img width="466" height="363" alt="Default chatbot in the corner of the page" src="https://github.com/user-attachments/assets/6ed6ce90-ad29-4fed-a13f-da99d04bfdfb" />

## Chatbot block within course material
Chatbots can be included within the course material on a course page. In the course management page / settings, select the tab 'Pages' and edit a page to open the page editor.

In the page editor, you can add a block called Chatbot like any other block (if chatbots are enabled on the course). 

<img width="460" height="264" alt="Chatbot block in the page editor" src="https://github.com/user-attachments/assets/26de4f72-c661-46dc-8f82-fdfa0de68649" />

You can select the chatbot that you wish to let the students use here. The selected chatbot can't be the default chatbot or a chatbot that is not enabled to students. Then, the chatbot will appear in this location on the page.

<img width="774" height="575" alt="Chatbot within the course material" src="https://github.com/user-attachments/assets/2b1d349e-799b-4eca-affe-3b991f9aa83a" />

## Troubleshooting

### My chatbot doesn't answer and only sends an empty bubble

This can be because of a token limit that is too low. Try increasing it and think what is a reasonable length you want. Note that if you use a thinking model, the thinking tokens also fall under this limit, so you may need a much higher token limit than expected. 