`Author`: _Joshua Eastgaard_<br>
`Purpose`: _Describe the interaction between the application and Firebase Database._<br>
`Status`: **In Progress**

# Database Manager:

![Database Flow](https://github.com/CMPUT301F22T32/Happy-Meals/blob/master/doc/Images/DatabaseManager%20Template.drawio%20(1).png)

## Class Design(s):

### **DatabaseManager.java**
This class will be in charge of all Firebase Database Interactions
|**Global Variables**| Description |
| --- | --- |
| private Collection collection | The collection is fetched based on the Device's Physical IP Address. |

**DatabaseManager():**
* Takes no parameters
* Will set up a collection to be referenced under the device's physical IP address.
* Connects to Firebase Database set up by Gradle.

**private Collection setupCollection():**
* Returns a collection based on the physical IP of the device.
* If IP cannot be accessed will throw an exception.
* If collection cannot be returned, throws an exception

**public Ingredient getIngredient( String ingredient ):**

| **Parmeters** | Description |
| --- | --- |
| String ingredient | The string values which represent the ingredient being requested. This is required to be unique in the database. |

* Creates an Ingredient object based on the Database strings fetched from Firebase.
* Determined off the Ingredients Document values


**public Recipe getRecipe( String recipe ):**

| **Parmeters** | Description |
| --- | --- |
| String recipe| The string values which represent the recipe being requested. This is required to be unique in the database. |

* Creates a Recipe object based on the Database strings fetched from Firebase.
* Determined off the Recipe Document Values.

**public MealPlan getMealPlan( String mealPlan ):**

| **Parmeters** | Description |
| --- | --- |
| String mealPlan| The string values which represent the mealPlan being requested. This is required to be unique in the database. |

* Creates a MealPlan object based on the Database strings fetched from Firebase.
    * The values in the meal plan document will hold a list of recipes assigned to a date.
    * These recipes will be added to the object.

