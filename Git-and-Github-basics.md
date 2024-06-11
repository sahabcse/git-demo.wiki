# What is git?

Git is a Version Control System (VCS) designed to make it easier to have multiple versions of a code base, 
sometimes across multiple developers or teams. It allows you to see changes you make to your code and easily 
revert them.

                * Distributed System
                Every developer has a local copy of the entire project history.
                * Snapshots:
                Each commit is a full snapshot of the project.
                * Branching and Merging
                Allows for flexible branching and merging.
                * Lightweight
                Efficient and quick operations.

# what is Github?

Github.com is a website that hosts git repositories on a remote server

                * Hosting repositories on Github facilitates the sharing of codebases among teams by providing a GUI to easily                      
                fork or clone repos to a local machine.
                * Access control and collaboration features.
                * Integrates with many tools and services.

# Setting up git?

		Download and install the git software based upon the OS
# Basic Git Commands
Setup:
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
# Creating a Repository:
git init
# Cloning a Repository:
git clone <repository_url>
# Basic Workflow:
git add <file>
git commit -m "Commit message"
git push
git pull
# Status 
git log - command shows the details information
git status - Viewing the status


# Connecting git with Github

		In order to prevent having to enter your password each time you push up to Github, you must configure git and Github to recognize 
		Secured Shell (SSH) keys that you generate.
                To generate the token-based authentication >> go to your profile >> settings >> Developer setting >> Tokens >> crate a new Personal 
                access tokens
# Git information

		
# Git environment
		
		* Git has 3 places to move the files
		1) Working
		2) Staging
		3) Commit

		* File states
		1) Tracked - Files are exist in the previous snapshot or commit
		2) Untracked - New files added since the last commit
		
		* Tracked files
		Unmodifies - Files haven't changed since the last commit
		Modified - Files have been changed 
		Staged - File moved into stage environment

		