# Architecture Diagram 

![image](https://github.com/user-attachments/assets/e0e3bdfe-1ef9-475b-a46c-940bc0a7a7db)

# Architectural Diagram Summary Narrative

**User Interface:** This is where users interact with the software. It includes screens for logging in, entering new words and their comprehension scores, updating scores, and generating and viewing reports.

**Application Logic:** This layer handles the core functionality of the software. It includes:

          Authentication: Manages user login and logout, tracking the time of login.
          Data Processing: Handles the input and update of words, comprehension scores, and timestamps.
          Report Generation and View: Generates reports based on the comprehension scores of the words.

**Security Layer:** This layer ensures user authentication and data availability based on user and scenarion

**Reporting Layer:** This layer is responsible for generating and visualizing reports. It includes:
          
          Report Generation: Compiles data into meaningful reports.
          Data Visualization: Presents data in a visual format, such as charts or graphs, to make it easier to understand.

**Database Layer:** This layer stores all the data, including user information, words, comprehension scores, and timestamps. It ensures that data is saved and retrieved efficiently.

**File Layer:** This layer manages file storage and retrieval. It includes:

          File Storage: Stores files related to user data, such as reports or backups.
          File Management: Handles the organization, access, and retrieval of files.
