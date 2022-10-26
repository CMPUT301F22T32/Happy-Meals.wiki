# October 24<sup>th</sup>, 2022 @ 5pm<br/>
## Location: Discord<br/>

## Agenda
* GitHub Actions (1 hr)
* Sprint goals for this week

### Meeting Minutes:
**Kaitlyn**

**Josh**

**Sophia**

**Brandon**

***

### Key Take-aways: <br/>
* Google drive folder is shared with teammates (check your email/google drive)
* Use activities for most actions and fragments in specific instances (eg Date Picker)
* Get the basic functionality for the app complete for this sprint
    * Navigation page - Page is made, does not have event handles
    * View Ingredient list, delete ingredient - Kaitlyn
    * Add ingredient - Sophia 
    * View Recipe list - Brandon
    * Database objects - Josh
* Remember to assign yourself to the User story you are working on
* Add to the UML table as the portion is complete
* Email prof asking about log in functionality
* When you work on an issue, create a branch put pull requests as soon as possible
* Every issue gets its own branch
* Same view for viewing and editing
* Every activity should be launched with result
* Define constants/enums with location and category
* TA recommends breaking up the database interaction class into multiple classes
    * DB Class just gets from DB and inserts object into DB
    * Every module should not be dependent on DB
    * eg. DB gets a recipe and sends it to a recipe class, the DB does not make a new recipe
    * Can also pass object parameters (will need to do less work in the DB class)
    * Everything gets stored in the database, but the database class should not directly modify information