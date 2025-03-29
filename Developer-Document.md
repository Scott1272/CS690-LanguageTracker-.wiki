## This guide is designed to assist future developers in replicating the project environment, setting up the development process, and efficiently maintaining and updating the LanguageTracker project

## Tools & Requirements 
* . NET SDK  : Required for building, running, and testing the application.
* • Git  :  Required for cloning the repository and managing code versions.
* • xUnit  : The testing framework used to write and run unit tests for the project.
* Spectre.Console :  Used for table format and report Generator format 

##  Setting Up the Project
* Ensure you have the necessary tools and requirements installed:
     * .NET SDK: Required for building, running, and testing the application.
     * Git: Required for cloning the repository and managing code versions.
     * xUnit: `The testing framework used to write and run unit tests for the project.

##  Cloning the Repository
* Open your terminal or command prompt.
* Navigate to the directory where you want to clone the project.
* Use the following command to clone the repository:
* git clone `https://github.com/Scott1272/CS690-LanguageTracker-/releases/download/v1.0.0/LanguageTracker.zip

## Development Practices
### 1. Branching
* Always create a new branch for any changes, rather than working directly in the main branch.
* Use a naming convention like feature/<feature-name> or bugfix/<issue-id>.
### 2. Committing & Pushing
* Commit your changes to your branch with a descriptive message explaining what has been changed:
* Example commit message: Added functionality to add new transportation stops
* Push your branch to the remote repository:
* git push origin <branch-name>
### 3. Creating Pull Requests
* After testing your changes locally:
* Go to GitHub and open a pull request from your branch to main.
* Describe the changes made, any issues fixed, or features added in the pull request description.
* Wait for the code review by another developer before proceeding to merge.
### 4. Merging a Pull Request After Review
* Your pull request will need to be reviewed by one other person. Once it has been reviewed and feedback has been addressed, follow these steps to merge the request:
* Ensure all checks have passed (e.g., tests, linters, etc.).
* Address any review comments:
* Push additional changes if needed based on feedback.
### 5. When ready to merge:
* Click the Merge pull request button in GitHub.
* Choose the merge method:
* Create a merge commit: Standard merge, keeps the commit history.
* Squash and merge: Combines all commits into one commit, maintaining a cleaner history.
* Rebase and merge: Rewrites the commit history to integrate the changes in a linear fashion.
* After merging, delete the branch (if it's no longer needed) to keep the repository clean.

### 6. Creating a Release for LanguageTracker
* Build the Application To build the application, use the following command:
             `dotnet publish`
* Create a Zip File After building the application, navigate to the output folder containing the compiled .dll and other necessary files. Zip this folder for distribution.
`cd LanguageTracker/bin/Release/net8.0`
`zip -r LanguageTracker.zip`

### 7. Create a GitHub Release On GitHub, go to the Releases section of the repository.
* Click Create a new release.
* Attach the zip file to the release.
* Tag the release with an appropriate version (e.g., v1.0.0).
* Add release notes that describe new features, changes, or fixes included in the release.
