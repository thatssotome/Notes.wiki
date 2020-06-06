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


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Note.cs in Models: Multipage vs [Database](https://github.com/thatssotome/Notes/blob/Database/README.md)  
 ------
 ![notecscomparison](https://github.com/thatssotome/Notes/blob/Database/notecscomp.PNG)


***
### App.xaml.cs 
- [x] Hiddened backend application of the app

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; App.xaml.cs: Multipage vs Database    
 ------
 ![noteappcomparison](https://github.com/thatssotome/Notes/blob/Database/noteappcomp.PNG)

***
### NotesPage.xaml.cs 
- [x] Synchronize notes page list view of the data in the database with notes item in local app 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; NotesPage.xaml.cs : Multipage vs Database    
 ------
   ![notespagecomparison](https://github.com/thatssotome/Notes/blob/Database/notespagecomp.PNG)

***
### NoteEntryPage.xaml.cs 

- [x] Synchronize notes entry, and execute the `OnSaveButtonClicked`  (event handler ) with Database

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; NoteEntryPage.xaml.cs  : Multipage vs Database    
 ------
![noteentrycomparison](https://github.com/thatssotome/Notes/blob/Database/noteentrycomp.PNG) 
***

| App           | Files         | MultiPage | Database |
| ------------- |:-------------:| ---------:|----------|
| ![app](https://github.com/thatssotome/Notes/blob/master/newapp.PNG)   | App.xaml.cs<br>App.xaml.cs</br> | ![multi](https://github.com/thatssotome/Notes/blob/Database/noteentrymulti.png)|![data](https://github.com/thatssotome/Notes/blob/Database/noteentrydata.png)|
| function connection to database | NoteDatabase.cs | add the file|![data](https://github.com/thatssotome/Notes/blob/Database/noteentrydata.png)|
| changes to note.cs      | Note.cs      |   ![multi](https://github.com/thatssotome/Notes/blob/Database/noteentrymulti.png) | ![data](https://github.com/thatssotome/Notes/blob/Database/noteentrydata.png)|
| ![app](https://github.com/thatssotome/Notes/blob/master/newapp.PNG) | NoteEntryPage.xaml.cs      |   ![data](https://github.com/thatssotome/Notes/blob/Database/noteentrymulti.png) | ![multi](https://github.com/thatssotome/Notes/blob/Database/noteentrymulti.png)|
| ![app](https://github.com/thatssotome/Notes/blob/master/newapp.PNG) | NotePage.xaml.cs      |   ![data](https://github.com/thatssotome/Notes/blob/Database/noteentrymulti.png) | ![multi](https://github.com/thatssotome/Notes/blob/Database/noteentrymulti.png)|

| MultiPage          | Database         | 
| :----------------: |:----------------:|
|notefiles ![multi](https://github.com/thatssotome/Notes/blob/Database/noteentrymulti.png)  |notefiles![multi](https://github.com/thatssotome/Notes/blob/Database/noteentrymulti.png) |

# Styling
### App.xaml 
* `Application.Resources` –add styles and values to the ResourceDictionary on application-level 
* `Thickness x:Key` –defines the Thickness values for the ResourceDictionary 
* `Color x:Key` –defines the Color values for the ResourceDictionary 
* `Style TargetType="{x:Type NavigationPage}"` –add _implicit_ styles for **NavigationPage** to the ResourceDictionary 
* `Style TargetType="{x:Type ContentPage}"` –add _implicit_ styles for **ContentPage** to the ResourceDictionary 
All the styles made in the application-level ResourceDictionary can be used throughout the app 

### NotesPage.xaml 
* `ContentPage.Resources` –added implicit styles to the **ListView** for the NotesPage ResourceDictionary
  * The styles will be used for this page and this page only 
* `StaticResource PageMargin` –set the value of the **Margin** for the _ListView_ that was define in _App.xaml_ **Application.Resources** which is **20**

### NotesEntryPage.xaml
* `ContentPage.Resources` –add  implicit styles for Editor and Button to the Resource Dictionary of the _NotesEntryPage.xaml_  
* _Editor_ –the set the value of the **BackgroundColor** property to **AppBackgroundColor** in **App.xaml** 
* _Button_ –set the value for the property of **FontSize**, **BackgroundColor**, **TextColor**, **CornerRadius** 
* `ApplyToDerivedTypes` – set to be **True**, apply ONE single style to all the property of the **TargetType** button, so all the button style on the NoteEntryPage, as opposed to just one button instances, if the **ApplyToDerivedTypes** was not set 

# Styling
- [x] All the functions and layouts are done 
- [x] Aesthetics and Customization

* Styling the page: App.xaml, NoteEntryPage.xaml, NotePage.xaml 
* App.xaml define values, and codes that can be used throughout the app 
* NoteEntryPage.xaml and NotePage.xaml uses implicit styles in the App.xaml resource dictionary, and also its own implicit style for each Target Type of its page 


### App.xaml 
* `Application.Resources` –add styles and values to the ResourceDictionary on application-level 
* `Thickness x:Key` –defines the Thickness values for the ResourceDictionary 
* `Color x:Key` –defines the Color values for the ResourceDictionary 
* `Style TargetType="{x:Type NavigationPage}"` –add _implicit_ styles for **NavigationPage** to the ResourceDictionary 
* `Style TargetType="{x:Type ContentPage}"` –add _implicit_ styles for **ContentPage** to the ResourceDictionary 
All the styles made in the application-level ResourceDictionary can be used throughout the app 

### NotesPage.xaml 
* `ContentPage.Resources` –added implicit styles to the **ListView** for the NotesPage ResourceDictionary
  * The styles will be used for this page and this page only 
* `StaticResource PageMargin` –set the value of the **Margin** for the _ListView_ that was define in _App.xaml_ **Application.Resources** which is **20**

### NotesEntryPage.xaml
* `ContentPage.Resources` –add  implicit styles for Editor and Button to the Resource Dictionary of the _NotesEntryPage.xaml_  
* _Editor_ –the set the value of the **BackgroundColor** property to **AppBackgroundColor** in **App.xaml** 
* _Button_ –set the value for the property of **FontSize**, **BackgroundColor**, **TextColor**, **CornerRadius** 
* `ApplyToDerivedTypes` – set to be **True**, apply ONE single style to all the property of the **TargetType** button, so all the button style on the NoteEntryPage, as opposed to just one button instances, if the **ApplyToDerivedTypes** was not set 



