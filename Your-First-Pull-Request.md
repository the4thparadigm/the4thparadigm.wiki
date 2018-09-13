> Before beginning, make sure you have an IDE and Git installed.

# Introduction

First off, let's go over some key vocabulary.
* **Branch**: A separate version of the project where you can work without changing the live version. 
* **Commit**: A way to containerize specific changes.
* **Master**: A special branch that holds the live version of the project.
* **Merge**: Combining two branches. Most commonly, branches created by contributors are merged with master to integrate a new feature or bugfix.
* **Pull request**: A request from a developer to have their branch merged with master. This is like "turning in" your work.
* **Repository**: A directory that holds project files on GitHub. In general, a repository represents a project or program.
* **Fork**: A copy of a repository on your GitHub account.
For your first pull request, you'll be adding a biography for yourself to our members page.

# Setting up
The first thing you need to do is set up a local copy of the project on your machine. 
* Start by forking the website repository. This can be thought of as mirroring the project on your profile.
* Now, navigate to your fork, (yourusername/csudsc.github.io) and click on "clone or download". Copy the link to your clipboard. 
* Open a terminal emulator and type `git clone ` then paste the link from your clipboard. Press enter to run the command. This will download a copy of your fork onto your computer.
* Git uses **branches** to keep track of new features, changes, and bugfixes. Create a new branch with the command `git checkout -b example-branch-name`. `git checkout` switches branches, and the `-b` tag tells the terminal that you are switching to a new branch, the name of which you will specify. Branch names should be short, hyphen-separated descriptions of the branch's purpose. For this exercise, you can call it something like `add-dawson-bio`.

# Making changes
You should be ready to start working on your changes now. Open the about.html in your IDE. Read through the code and try to get an understanding of how it works. Here are some things you should pay attention to:
* HTML uses 'tags' to format a webpage. For example, `<p></p>` denotes a paragraph. `<p> Hello world </p>` would create a paragraph with the content "Hello world".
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