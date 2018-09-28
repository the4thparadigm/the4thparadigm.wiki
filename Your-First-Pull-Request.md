> Before beginning, make sure you have an IDE and Git installed.

## Introduction

First off, let's go over some key vocabulary.
* **Branch**: A separate version of the project where you can work without changing the live version. 
* **Commit**: A way to containerize specific changes.
* **Master**: A special branch that holds the live version of the project.
* **Merge**: Combining two branches. Most commonly, branches created by contributors are merged with master to integrate a new feature or bugfix.
* **Pull request**: A request from a developer to have their branch merged with master. This is like "turning in" your work.
* **Repository**: A directory that holds project files on GitHub. In general, a repository represents a project or program.
* **Fork**: A copy of a repository on your GitHub account.
For your first pull request, you'll be adding a biography for yourself to our members page.

## Setting up
The first thing you need to do is set up a local copy of the project on your machine. 
* Start by forking the website repository. This can be thought of as mirroring the project on your profile.
* Now, navigate to your fork, (yourusername/the4thparadigm) and click on "clone or download". Copy the link to your clipboard. 
* Open a terminal emulator and type `git clone ` then paste the link from your clipboard. Press enter to run the command. This will download a copy of your fork onto your computer.
* Git uses **branches** to keep track of new features, changes, and bugfixes. Create a new branch with the command `git checkout -b example-branch-name`. `git checkout` switches branches, and the `-b` tag tells the terminal that you are switching to a new branch, the name of which you will specify. Branch names should be short, hyphen-separated descriptions of the branch's purpose. For this exercise, you can call it something like `add-dawson-bio`.
* Finally, you must identify where your changes will be going after you've worked on them. This is called the **upstream**. In a browser, navigate to the origin project (the4thparadigm/the4thparadigm) and click "clone or download." Copy the link to your clipboard. In the terminal, type `git remote add upstream ` and paste the link from your clipboard.

## Making changes
You should be ready to start working on your changes now. Open the about.html in your IDE. Read through the code and try to get an understanding of how it works. Here are some things you should pay attention to:
* HTML uses **tags** to format a webpage. For example, `<p></p>` denotes a paragraph. 
```
<p> Hello world </p>
```
This code would create a paragraph with the content "Hello world".
* All content in an HTML document must be closed within tags.
* Tags are hierarchical. In other words, any tag could contain any number other tags, each of which could contain tags, and so on. It looks like this:
```
<div>
    <h1>
        <p>
        </p>
        <p>
        </p>
    <h1>
    </h1>
</div
```
* Identify where your bio should go and add it inside of a new `<p></p>`. Simply copy the format of the bio that is already on the page.
* After you've made your change, you need to make a **commit**. To do this, start by staging the file that you want to commit by executing the command `git add about.html`. Then, commit the file with `git commit about.html`. A commit can be thought of as a record of a change to your branch. You should make a commit for every individual change you make. For this exercise, one commit is sufficient.
* Note: If adding an image as well use the command `git add .` and `git commit -a` these commands will include all changed files and not just the about.html page.

## Pull requests
* The next step is to **push** your changes to GitHub. To send the data containing your changes, execute `git push origin add-dawson-bio` (replace the branch name with the name of the branch that you created). 
* After you've pushed, navigate to the project repository on GitHub and you should see your branch appear in a yellow box. Click on the green button that says "compare and pull request." 
* Ensure that the base repository is the4thparadigm/the4thparadigm, the base branch is master, the forked repository is yourusername/the4thparadigm, and the head branch is the branch that you created.
* Click on the files changed tab. Locate your changes and ensure they are only changing what you intended to.
* Name your pull request. Pull request names should be in the present tense, e.g. "Add biography for Dawson."
* Give a description of your pull request. For this exercise, it's not very important to have a proper description, but in general you should try your best to detail all aspects of your proposed change and why you are proposing them. 
* Submit your pull request!