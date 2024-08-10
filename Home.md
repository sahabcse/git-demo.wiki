
# What is git?

		Git is a Version Control System (VCS) designed to make it easier to have multiple versions of a code base. 
* It allows you to see changes you make to your code and easily revert them
* Over 70% of developers use Git!
* Developers can work together from anywhere in the world.
* Developers can see the full history of the project.


# what is Github?
		Github.com is a website that hosts git repositories on a remote server

		Hosting repositories on Github facilitates the sharing of codebases among teams by providing a GUI to easily fork or clone repos to a local machine

# Setting up git?

		Download and install the git software based upon the OS
		git config --global user.name
		git config --global user.emaili

# Connecting git with Github

		In order to prevent having to enter your password each time you push up to Github, you must configure git and Github to recognize 
		Secured Shell (SSH) keys that you generate.

# Git information

		git log - command shows the details information

# Git environment
		
		Git has 3 places to move the files
		1) Working
		2) Staging
		3) Commit

		File states
		1) Tracked - Files are exsist in the previous snapshot or commit
		2) Untracked - New files added since the last commit
		
		Tracked files
		Unmodifies - Files haven't changed since the last commit
		Modified - Files have been changed 
		Staged - File moved into stage environment

		git status - Viewing the status