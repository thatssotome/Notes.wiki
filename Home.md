# General Purpose of Making this App 
- [x] Test the multi-platform software used to create mobile apps 
- [x] Allow users to connect to the database  
- [x] Allow users to add, edit, and delete items(notes) on the app and the database 
- [x] Synchronizing with the local application and the database 
- [x] Run Android Simulation to test Android deployment 
- [x] Run iPhone simulation WITHOUT owning a MAC to test iOS deployment 

![final](https://github.com/thatssotome/Notes/blob/master/finalnote.JPG)
![database](https://github.com/thatssotome/Notes/blob/Database/databasenoteentry.PNG)


# 1. First is the [SinglePage ](https://github.com/thatssotome/Notes/blob/Singlepage/README.md)
- [x] Add, edit, save, and delete entry within ONE page 
- [x] Layouts and buttons functions 

![single](https://github.com/thatssotome/Notes/blob/master/single_entry.PNG) 


# 2. Turning the SinglePage to a [MultiPage](https://github.com/thatssotome/Notes/blob/Multipage/README.md)
- [x] Addition to the functions of SinglePage
- [x] Created Multiple pages: NoteEntry Page and a Notes Page 
- [x] Use “async”, to sync and link multiple pages together  and navigation within 
- [x] Database and local storage within the App
- [x] Allow user to add, edit, save, and delete

   ![multientry](https://github.com/thatssotome/Notes/blob/Multipage/mpp_note_entry.PNG)    ![multinotes](https://github.com/thatssotome/Notes/blob/Multipage/mpp_note.PNG) 

# 3. Connect  to a [Database](https://github.com/thatssotome/Notes/blob/Database/README.md)
- [x] Connect to a Database and API testing 
- [x] Synchronize local application storage to Database storage
- [x] Allow user to add, edit, save, and delete to database 

![database](https://github.com/thatssotome/Notes/blob/Database/database.PNG) ![database](https://github.com/thatssotome/Notes/blob/Database/databasenoteentry.PNG)


***
# Comparison: Multipage vs Database
 ### Note.cs in Models
- [x] Storage of notes data in the database Note class in Model folder to store data 
- [x] Marked the `ID` of the Note class with `PrimaryKey` and `AutoIncrement` 


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  [Multipage](https://github.com/thatssotome/Notes/blob/Multipage/Notes/Models/Note.cs) vs [Database](https://github.com/thatssotome/Notes/blob/Database/Notes/Models/Note.cs)  
 ------

![notecscomparison](https://github.com/thatssotome/Notes/blob/Database/notecscomp.PNG)
***
### App.xaml.cs 
- [x] Hiddened backend application of the app

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Multipage](https://github.com/thatssotome/Notes/blob/Multipage/Notes/App.xaml.cs) vs [Database](https://github.com/thatssotome/Notes/blob/Database/Notes/App.xaml.cs) 
 ------

![noteappcomparison](https://github.com/thatssotome/Notes/blob/Database/noteappcomp.PNG)
***
### NotesPage.xaml.cs 
- [x] Synchronize notes page list view of the data in the database with notes item in local app 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Multipage](https://github.com/thatssotome/Notes/blob/Multipage/Notes/NotesPage.xaml.cs) vs [Database](https://github.com/thatssotome/Notes/blob/Database/Notes/NotesPage.xaml.cs)
 ------

|Multipage        | Database     |
| :----------------: |:----------------:|
|![notespagecomparison](https://github.com/thatssotome/Notes/blob/Database/notespagecompmpp.PNG) |  ![notespagecomparison](https://github.com/thatssotome/Notes/blob/Database/notespagecompdata.PNG) |
| ![multinotes](https://github.com/thatssotome/Notes/blob/Multipage/mpp_note.PNG)  |![database](https://github.com/thatssotome/Notes/blob/Database/database.PNG) |

***
### NoteEntryPage.xaml.cs 

- [x] Synchronize notes entry, and execute the `OnSaveButtonClicked`  (event handler ) with Database

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [Multipage](https://github.com/thatssotome/Notes/blob/Multipage/Notes/NoteEntryPage.xaml.cs) vs [Database](https://github.com/thatssotome/Notes/blob/Database/Notes/NoteEntryPage.xaml.cs)    
 ------

|Multipage        | Database     |
| :----------------: |:----------------:|
|![notespagecomparison](https://github.com/thatssotome/Notes/blob/Database/noteentrycompmpp.PNG) | ![notespagecomparison](https://github.com/thatssotome/Notes/blob/Database/noteentrycompdata.PNG)  |
|![multientry](https://github.com/thatssotome/Notes/blob/Multipage/mpp_note_entry.PNG)  |![dataentry](https://github.com/thatssotome/Notes/blob/Database/databasenoteentry.PNG) |
***
# Styling
- [x] All the functions and layouts are done 
- [x] Aesthetics and Customization

* Styling the page: App.xaml, NoteEntryPage.xaml, NotePage.xaml 
* App.xaml define values, and codes that can be used throughout the app 
* NoteEntryPage.xaml and NotePage.xaml uses implicit styles in the App.xaml resource dictionary, and also its own implicit style for each Target Type of its page 

