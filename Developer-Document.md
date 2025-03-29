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
* Push your branch to the remote repository: git push origin <branch-name>
### 3. Creating Pull Requests
* Test changes locally, then open a pull request from the branch to main on GitHub.
* Describe changes, issues fixed, or features added, and wait for code review.
### 4. Merging a Pull Request After Review
* Ensure checks pass, address review comments, and push changes if needed.
* Click the Merge pull request button, choose a merge method (create a merge commit, squash and merge, or rebase and merge), and delete the branch if unnecessary.


### 5. Creating a Release for LanguageTracker
* Build with dotnet publish.
            `dotnet publish`
* Navigate dotnet publish to:    
            `cd LanguageTracker/bin/Release/net8.0`
            `zip -r LanguageTracker.zip`

### 6. Create a GitHub Release On GitHub, go to the Releases section of the repository.
* Click Create a new release.
* Attach the zip file to the release.
* Tag the release with an appropriate version (e.g., v1.0.0).
* Add release notes that describe new features, changes, or fixes included in the release.
