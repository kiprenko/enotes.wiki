## ****1)	The subject area of software development****
_“System for managing users personal notes”_
## **2)	List the main precedents for using this software**
1) Storing personal notes for every user
2) Possibility for users to manage their notes (such as creating, editing, deleting, etc)
3) Registration possibility for further entering the site using credentials
4) Sharing notes using social media or email.
5) Guarantee of the full privacy of every user note
6) Possibility of the full deleting user account 
7) Possibility for users to delete their accounts momentarily including all their notes and information
3) Develop a deployed scenario for precedents
## **3.1) Interested persons of the precedent and their requirements:**
1)	User: can register his account, login using it and then store and manage his notes.
2)	Web-application administration: have all information about registered users and their notes.

## 3.2) The main actor of the precedent
User – anybody who has an account in the Enotes web-application.

## **3.3) Pre-conditions**
1) Web-application server must be active.
2) Database Server must be active.
3) User need to log in using his account.

## **3.4) The main successful scenario**
1) User creates a new note, fills needed fields, saves it and then he sees the recently created note in the Note Gallery View (Page with all current user notes).
2) User hits the "Edit" button at any note in his Notes Gallery view, changes some data in the note, saves changes and then he will see the updated note with all new changes.
3) The user deletes any of his notes and then he will not see this note at his Note Gallery View anymore.

## **3.5) The main scenario extensions or alternative stream**s
### **3.5.1) A user didn't fill the header field at the note:**
1) User is notified by text under the header field about not allowed empty header
2) The user writes his header text
3) The user saves the note
4) User sees the note in the Notes Gallery View

### **3.5.2) A user uses too many characters at the header/body field in his note:**
1) Users will be notified about allowed characters count by text under the field, and the field will not contain characters typed after limit reaching.
2) The user writes allowed count of characters at the field and saves the note.
3) The note will be saved successfully and the user will see it in his Note Gallery View.

## **3.6) Post-conditions**
1) Saved notes with correctly filled data will be successfully stored database.
2) User sees all his notes in Notes Gallery view.
3) Any changes made in a note by editing it will replace old the note data and the user will see new data in Notes Gallery View.
4) After deleting the note, it will be moved into Trash bucket and the user will not see the note in Notes Gallery View page but will see it in the Trash bucket page.

## **3.7) Special precedent non-functional requirements**
1) All users’ notes need to be encrypted and have full privacy.
2) Provide dark and light themes of the site.
3) Provide account deleting, including deleting of all the account notes.

## **3.8) A list of required technologies and accessories**
1) The PS must be designed as a Web-based system. 
2) The PS must use Google Analytics.
3) The PS must use relational database.
