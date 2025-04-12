# User Interface Design
User types : `dotnet run` 

## 1. Select User Role > Select user role "Mateo" or "View Vocabulary Report" 
![image](https://github.com/user-attachments/assets/d1d12b0c-3831-46fe-95ff-fc648b6faaba)

## 2. If Mateo User role is select Option actions will be presented 
     * Option will be given to "Enter new Word", "Update Comprehension Score" 
     * User can select from Drop down List 
![image](https://github.com/user-attachments/assets/a3cd89b0-6980-447c-a822-73a3ff7c57e4)

## 3. User Enters a New Word 
* User will be asked to enter a new word
* Solution will identify if the word is already in vocabulary in tracker
* If not, user will be asked to enter the level of comprehension 

_EXAMPLE 1: In this example the user entered the word _**"Whale"**_ The system responded with _**"The word you entered does not exist in the file" **_.  Then allows the user to select the level of comprehension_
![image](https://github.com/user-attachments/assets/b8495018-822e-4b16-924a-c67bfe46fb70)

_EXAMPLE 2: In this example the user entered the word **`"Fish"`** and the solution responds with the following "The word you have entered already exists in the file. Please select the level of comprehension." then allows the user to enter their level of comprehension. _

![image](https://github.com/user-attachments/assets/d6577345-97ad-4abc-aca9-1a19e03340fc)

## 4. User selects comprehension score 
     * User Selects Comprehension Score for that word > Select from drop down
     * Selection options are: "Just Started, Still learning, Very Fluent" 
![image](https://github.com/user-attachments/assets/2df0dd24-3fb8-4912-8ae7-d93008f034ab)

* Once user selects comprehension level and hits enter on keyboard. The date of the comprehension is automatically recorded through Auto Date dd/mm/yyyy is attached to comprehension score and word 

## 5. Post Comprehension Score 
Once comprehension score is selected and enter the following will be presented to the user: 
![image](https://github.com/user-attachments/assets/d492cd01-d1cc-4748-910d-c6867b0e5648)
 User will be reminded the word entered and comprehension level that was entered. Thenw ill be give option to continue working in app or quit.  

## 6. User Selects Quit. 
* Solution logs them out

   
## 7. User Selects "View Vocabulary Report"  
     * User selects View Vocabulary Report from main menu

![image](https://github.com/user-attachments/assets/9bd599b7-6e26-4c7e-b7e0-eb279a1fd7b5)
     * Report views show the following:
       * Summary Information  
          * Number of words learned and entered in the solution
          * Number of words by each comprehension level
     * Table View
          * Word Learned 
          * Comprehension Score for that word
          * Date that comprehension score was last updated 
     * Report Displays in a table format with three columns (word, comprehension score, and 

## 8. User Log Out
* User selects done in main menu to log out 