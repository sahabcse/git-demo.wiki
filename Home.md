
# What is git?

		Git is a Version Control System (VCS) designed to make it easier to have multiple versions of a code base. 
* It allows you to see changes you make to your code and easily revert them
* Over 70% of developers use Git!
* Developers can work together from anywhere in the world.
* Developers can see the full history of the project.


# what is Github?
		Github.com is a website that hosts git repositories on a remote server

* Git is not the same as GitHub.
* GitHub makes tools that use Git.
* GitHub is the largest host of source code in the world, and has been owned by Microsoft since 2018.		

# What does Git do
* Manage projects with Repositories
* Clone a project to work on a local copy
* Control and track changes with Staging and Committing
* Branch and Merge to allow for work on different parts and versions of a project
* Pull the latest version of the project to a local copy
* Push local updates to the main project


# Working with Git
* Initialize Git on a folder, making it a Repository
* Git now creates a hidden folder to keep track of changes in that folder
* When a file is changed, added or deleted, it is considered modified
* You select the modified files you want to Stage
* The Staged files are Committed, which prompts Git to store a permanent snapshot of the files
* Git allows you to see the full history of every commit.
* You can revert back to any previous commit.
* Git does not store a separate copy of every file in every commit, but keeps track of changes made in each commit!

# Using Git with Command Line
To start using Git, we are first going to open up our Command shell.

For Windows, you can use Git bash, which comes included in Git for Windows. For Mac and Linux you can use the built-in terminal.

The first thing we need to do, is to check if Git is properly installed:
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git-version.png?raw=true)


# Setting up git?

		Download and install the git software based upon the OS
		git config --global user.name
		git config --global user.email
# Creating Git Folder
Now, let's create a new folder for our project, Once you have navigated to the correct folder, you can initialize Git on that folder:
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20dir%20add%20and%20init.png)

# Git Adding New Files
Create a new file using your favorite text editor. Then save or move it to the folder you just created.
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20file%20create.png)

Then we check the Git status and see if it is a part of our repo:

![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20tracked.jpg)

Now Git is aware of the file, but has not added it to our repository!

Files in your Git repository folder can be in one of 2 states:

* Tracked - files that Git knows about and are added to the repository
* Untracked - files that are in your working directory, but not added to the repository
When you first add files to an empty repository, they are all untracked. To get Git to track them, you need to stage them, or add them to the staging environment.

# Git environment
		
		Git has 3 places to move the files
		1) Working
		2) Staging
		3) Commit

One of the core functions of Git is the concepts of the Staging Environment, and the Commit.

As you are working, you may be adding, editing and removing files. But whenever you hit a milestone or finish a part of the work, you should add the files to a Staging Environment.

Staged files are files that are ready to be committed to the repository you are working on.
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20stage.jpg)

Since we have finished our work, we are ready move from stage to commit for our repo.

Adding commits keep track of our progress and changes as we work. Git considers each commit change point or "save point". It is a point in the project you can go back to if you find a bug, or want to make a change.

When we commit, we should always include a message.
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20commit.jpg)

By adding clear messages to each commit, it is easy for yourself (and others) to see what has changed and when.
		
		Tracked files
		Unmodifies - Files haven't changed since the last commit
		Modified - Files have been changed 
		Staged - File moved into stage environment

![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20stages1.jpg)

		git status - Viewing the status
# Git information

		git log - command shows the details information
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20log.jpg)

# Git Help
If you are having trouble remembering commands or options for commands, you can use Git help.

There are a couple of different ways you can use the help command in command line:

* git command -help -  See all the available options for the specific command
* git help --all -  See all possible commands

# Git Branch
In Git, a branch is a new/separate version of the main repository.
* Branches allow you to work on different parts of a project without impacting the main branch.
* When the work is complete, a branch can be merged with the main project.
* You can even switch between branches and work on different projects without them interfering with each other.
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20branch.jpg)

# Git Branch Merge
The git merge command is used in Git to combine the changes from two different branches into a single branch. This is typically used when you've finished working on a feature or a set of changes on a feature branch and you want to integrate those changes back into the main branch or another branch.
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20merge.jpg)

# GitHub
Create a Repository on GitHub
Now that you have made a GitHub account, sign in, and create a new Repo:
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/github%20repo.jpg)
P* ush an existing repository from the command line
* git remote add origin https://github.com/sahabcse/Project-demo.git
* git branch -M main
* git push -u origin main

![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20remote.jpg)

![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20remote1.jpg)

# Git Push to GitHub
Push Changes to GitHub
Let's try making some changes to our local git and pushing them to GitHub.
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20push.jpg)
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20push1.jpg)

# Git Pull
* Pull is a combination of fetch and merge. It is used to pull all changes from a remote repository into the branch you are working on.
* Git Fetch - fetch gets all the change history of a tracked branch/repo
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20fetch1.jpg)
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20pull.jpg)

# GitHub Branch
* Create a New Branch on GitHub
* On GitHub, access your repository and click the "master" branch button.
* There you can create a new Branch. Type in a descriptive name, and click Create branch:
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/github%20branch.jpg)
* The branch should now be created and active. You can confirm which branch you are working on by looking at the branch button.
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20branch1.jpg)
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20branch2.jpg)
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20branch3.jpg)
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20branch4.jpg)
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20branch5.jpg)
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20branch6.jpg)
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20branch7.jpg)

![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/git%20branch8.jpg)

* Git Push Branch to GitHub
Let's try to create a new local branch, and push that to GitHub.
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/github%20push1.jpg)
![](https://github.com/sahabcse/git-demo/blob/main/basics/Images/github%20push2.jpg)
