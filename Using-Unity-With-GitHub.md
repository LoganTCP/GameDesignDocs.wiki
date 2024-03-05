## Introduction
### Why should you use GitHub?
GitHub is more than just a platform for storing code — it's a powerful tool for collaboration, version control, and project management. Here's why you should consider using GitHub for your Unity projects:

* Collaboration:
Work together seamlessly with classmates, teammates, or even industry professionals.
Share your projects with others, gather feedback, and contribute to open-source projects.
* Version Control:
Keep track of changes made to your project over time.
Easily revert to previous versions if something goes wrong or if you want to explore different ideas.
* Backup and Sync:
Safeguard your work by storing it in the cloud.
Access your projects from anywhere and ensure that your progress is always up-to-date.

### This guide assumes...
* You have installed:
    * GitHub Desktop
    * Git CLI
    * Git LFS  
All steps to install these can be found in [Installing Git LFS](https://github.com/LoganTCP/GameDesignDocs/wiki/Installing-Git-LFS)

### Using with a new project
1. Create a new project (Note: if you already have a project, you can skip this step.)
2. If it's open, close the project
3. Click the three-dots next to your project in the Unity Hub, then Show in Explorer. This will open a Windows Explorer window at the project directory. (Make sure you are in the actual project folder not outside of it!)
![Show In Explorer Image](image-2.png)
4. Open GitHub Desktop and create a new repository
* Select "Add > Create New Repository..."
![Create New Repo Image](image-5.png)
* Type in a project name you wish (Note: some characters may cause Unity to not open a project unless you change the folder name)
* If you wish you may create a description of your repository.
* Take note of the Local path; you will need to navigate here later.
* A README is a text file users will see when they view your project on GitHub. Selecting "Initialize this repository with a README" is highly recommended!
* Git ignore are the files you wish to ignore saving to Git (Ex: User settings, Temporary files, and other computer specific files). Choose the Unity template for this.
* License is a legal document disclosing copyright information of your project. I use GNU GPLv3, but you can use whatever you feel is best for your project.  
![New Repo Dialog](image-6.png)
5. Copy the Repo files to your project.
* Once you create this repo on your computer, you will need to open the file location. Press Repository at the top and choose Show in Explorer, or Ctrl + Shift + F on your keyboard.
![Show in explorer image](image-7.png)
* Make sure in View > Show that Hidden items is selected! You will now be able to see all of the Git files.
![Hidden Items image](image-8.png)
* Select all of the files in there and copy them.
* Go back to the file window we opened previously with Unity and paste the files in that directory.
![Copy Git files to Unity Project](Copy-Git-Files.gif)
6. Delete the Temporary repository and open the Unity project.
* Back in the GitHub window, navigate to Repository > Remove or Ctrl + Backspace on your keyboard, make sure to select "Also move this repository to the Recycle Bin," then Remove. (You may not need to do this if you drag and drop).
![Remove from GitHub Desktop](image-9.png)
* Now choose "Add an Existing Repository from your hard drive...," Click Choose and navigate to the Unity project folder where you placed the Git files. Now Add repository!
![Adding the Unity Project](image-10.png)

Congratulations! You have made your first repo! However, we are not done yet... You will see that we have some changes in the window here. Let's Commit them to the repository!
### Committing on GitHub Desktop
1. Review your changes to your project. You can deselect which files you wish to not commit. (NOTE: If this is an existing or large project, refer to [Committing with Existing Project](#commitexist))
2. Write a Summary of the changes you have made to the project.
3. Now a description, going into more detail on what changed.
4. Commit to Main! (Note: this may take some time...) If you see a pop-up about Git LFS, refer to [Installing Git LFS](https://github.com/LoganTCP/GameDesignDocs/wiki/Installing-Git-LFS)
![Commit Changes](Commit-Changes.gif)
5. Now Push the changes to GitHub! (This is Publish in the Desktop app)
![Publish Repo](image-11.png)
![Publish Screen](image-12.png)  
Congrats! You are now on GitHub!
<a name="commitexist"></a>
### Committing With Existing Project  
You may notice that when you try to publish, or push, a ton of changes to your GitHub repo, you will get an error. GitHub has a bandwidth limit (how much data in total transmitted) which will stop you in the middle of pushing. To get around this, you have to commit these changes in stages. Select a chunk of changes, commit, push, repeat. Let's get started!
1. Deselect all of your changes with the check box at the top.
![Deselect Changes](Deselect-Changes.gif)
2. Highlight the first change and scroll down a good chunk. While holding ```Shift``` select a file.
![Select Changes](Select-Changes.gif)
3. Right-click one of the selected files and click ```Include```
![Include Changes](Include-Changes.gif)
4. Make an ```Initial Commit 1 of many```
![make Initial Commit](<Commit Changes.gif>)
5. Publish to GitHub
![Push to GitHub](<Push to GitHub.gif>)
6. Repeat until all changes have been pushed to GitHub.  
Note: If there is an error, undo the commit and try a smaller selection.