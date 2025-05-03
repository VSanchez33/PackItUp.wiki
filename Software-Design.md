
<img width="700" alt="Software Design UMl" src="https://github.com/user-attachments/assets/86c5a6d5-b2e7-4a19-ae78-e8a23ec421b9" />   

[Software Design UML for Pack It Up](https://github.com/user-attachments/files/20021807/Pack.It.Up.pdf)   

The system follows an MVC (Model-View-Controller) architecture to separate concerns effectively.
* Model Layer: Defines core data classes such as User, Location, Box, and Item.
* View Layer: Provides UI components for managing users, locations, boxes, and items.
* Controller Layer: Manages user interactions, updates views, and handles business logic.
A singleton DataManager class is used to store and retrieve data efficiently.

## Model Classes
The model classes are represented by solid lines with multiplicity (1->0...*) and a black diamond. This is because they have composition.

### User Class   
* Represents a system user who manages packing locations.
* Attributes: userID, userName, and locations.
* 1 User can have none or multiple locations.

### Location Class   
* Represents a physical location where boxes are stored.
* Attributes: locationID, locationName, boxes[].
* A User is needed for a Location to exist (User owns Location). 
* 1 Location can have none or multiple boxes. 

### Box Class   
* Represents a container holding multiple items.
* Attributes: boxID, boxName, boxOwner, boxDate, packingReason, items[].
* A Location is needed for a Box to exist (Location owns Box). 
* 1 Box can have none or multiple items.

### Item Class   
* Represents an individual item inside a box.
* Attributes: itemID, itemName, itemDate, itemPackStatus, itemOwner, itemAmount.
* A Box is needed for an Item to exist (Box owns Item).

## Controller Classes  
Controller classes manage UI events and interactions with the DataManager.
Their interactions with the dataManager and the model classes are represented with a dashed dependency arrow. This is because they hold references but do not "own" the data. Controller classes holds a 1 to 1 reference with their corresponding model class.

### UserController
* Manages user creation, deletion, and selection.
* Accesses User but does not own it permanently.

### UserHomeController
* Handles navigation between users.
* Accesses User but does not own it permanently.

### LocationController
* Manages location details.
* Accesses Location but does not own it permanently.

### LocationHomeController
* Handles listing and managing multiple locations.
* Accesses Location but does not own it permanently.

### BoxController
* Manages box details and modifications.
* Accesses Box but does not own it permanently.

### BoxHomeController
* Handles the overview of all boxes.
* Accesses Box but does not own it permanently.

### ItemController
* Manages individual item details.
* Accesses Item but does not own it permanently.

### ItemHomeController
* Handles listing and organizing items.
* Accesses Item but does not own it permanently.

## DataManagement

### DataManager Class  
DataManager has a 1 to many relationship with the model classes because it stores or retrieves their data, and is represented by a solid line. The Controller classes all have a dependency on the DataManager because they fetch data from or store data in the DataManager.   

* Stores lists of all users, locations, boxes, and items.
* Ensures a single instance of data storage using the Singleton Pattern (a class has only one instance, while providing a global access point to this instance).
* Methods:
    * getInstance(): Returns the single instance.
    * getUserList(), getBoxList(), getLocationList(), getItemList().
    * saveData(), loadData(): Manages persistent storage.

## Other Resources 
[Home](https://github.com/NMSU-CS-CS371/cs371-sp2025-teamproject-pack-it-up/wiki)    
[Domain Model](https://github.com/NMSU-CS-CS371/cs371-sp2025-teamproject-pack-it-up/wiki/Domain-Model)   
[Non-Functional Requirements](https://github.com/NMSU-CS-CS371/cs371-sp2025-teamproject-pack-it-up/wiki/Non%E2%80%90Functional-Requirements)    
[Problem Statement](https://github.com/NMSU-CS-CS371/cs371-sp2025-teamproject-pack-it-up/wiki/Problem-Statement)     
[Sprints](https://github.com/NMSU-CS-CS371/cs371-sp2025-teamproject-pack-it-up/wiki/Sprints)    
[User Stories](https://github.com/NMSU-CS-CS371/cs371-sp2025-teamproject-pack-it-up/wiki/User-Stories)    
[Verification and Validation](https://github.com/NMSU-CS-CS371/cs371-sp2025-teamproject-pack-it-up/wiki/Verification-and-Validation)