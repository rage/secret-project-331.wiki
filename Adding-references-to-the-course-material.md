This page describes how course authors can add references to the bottom of material pages. With this feature, each material page will show a list of all references that are referred to in the current page.

![image](https://user-images.githubusercontent.com/1922896/184093417-2f658736-89dc-4b3d-9f20-382bf6db47a8.png)


## Summary

* The references are added from the manage course interface using the `BibTeX`-format.
* You can copy the reference BibTex directly from `Google Scholar` or `Scopus` or `Web of Science`.
* To refer to the reference in the text write the following to a parahgraph: `\cite{bibtexidentifier}`.
* You can learn more about BibTex here: https://www.bibtex.com/g/bibtex-format/

## Example

This is an example on how to add a reference to the material using Google Scholar.

1. You will need you reference in the BibTeX format. Open a browser tab. Open Google Scholar: https://scholar.google.com/
2. Paste your reference information in the Google Scholar search.
3. Under your source, click Cite.
4. In the pop-up screen, click BibTeX.

![image](https://user-images.githubusercontent.com/1922896/184091436-bb243ed7-8d16-4140-9f5e-8324de3dd0ec.png)

5. Copy the BibTex reference. 
6. Go to your course material in courses.mooc.fi
7. Manage your course (cog icon)

![image](https://user-images.githubusercontent.com/1922896/184091570-beb7b09f-634e-48ce-8567-ab56fe9e9925.png)

8. Select the References tab
9. Click the ‘Add new reference’ button. 

![image](https://user-images.githubusercontent.com/1922896/184091720-689078ba-3fbd-48da-b5e1-db4603895087.png)

10. In the New reference window, paste the BibTex reference, you previously copied from Google Scholar. 
11. Click the Submit button.
12. To add reference to certain pages within a source or to do other edit, click on the Edit reference button. Insert pages in this format (before the closing curly bracket): `pages = {201--202}`,
13. Click Save button to confirm changes.
Now you have added the reference information in your course material’s list of references. Next, it is time to insert a reference to this source in the actual course material.  
14. Copy BibTeX identifier for your reference, which is the part of the reference before the first comma.

![image](https://user-images.githubusercontent.com/1922896/184091942-6e6c2cb8-6fe6-4c0f-85cd-3a7b3aaf582a.png)

15. Select the Pages tab. 
16. For the page you want to add the reference to, click the Edit page button.

![image](https://user-images.githubusercontent.com/1922896/184091972-10abe39d-80e9-4af7-bf6c-450db9997a96.png)

17. Find the part of the course material where you want to insert the reference. 
18. Insert the reference in this format: \cite{bibtexidentifier} (Replace the text within the curly brackets with the BibTex identifier you copied earlier.  
For example: `\cite{berg2019polku2030}` or `\cite{x}`.
19. To confirm changes, click the Save button.

![image](https://user-images.githubusercontent.com/1922896/184092112-fe8425c6-f9ae-4cdd-8f4d-c3762230e46c.png)


