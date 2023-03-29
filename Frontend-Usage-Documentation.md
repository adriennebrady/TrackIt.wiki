# About Component:

The AboutComponent is responsible for rendering the about page of the application. It displays information about the application and allows users to sign out if they are logged in.

`loggedIn()`: boolean: This method returns a boolean indicating whether the user is logged in or not.

`logOut()`: This method logs the user out of the application by calling the `logout()` method of the AuthService.

The component uses ngIf to conditionally render different content based on whether the user is logged in or not. A toolbar with links to the user's inventory, the about page, and a sign-out button is displayed if the user is logged in. If the user is not logged in, a toolbar with links to the home page, the about page, and a login and sign-up button is displayed.

The main content of the about page is displayed below the toolbar, with a title and two paragraphs describing the features of the application.


# Container Component
### Usage
The app-container component displays a container card with options to rename, move, and delete the container. It takes an @Input() of a Container object with the properties LocID, Name, and ParentID. It also takes an @Input() of the index of the container in its parent component's array.

`<app-container [container]="container" [index]="i"></app-container>`

### Container Card
The container card is displayed using the mat-card component from Angular Material. It displays the container name, location ID, and options menu.

### Options Menu
The options menu can be opened by clicking on the more_vert icon on the top right of the container card. It has two options:

**Rename**: Opens a dialog to rename the container.   

**Move**: Allows the user to move the container to a different location.

### Methods
`deleteContainer(index: number)`: Opens a confirmation dialog to delete the container.   

`seeInside(id: number)`: Navigates to the container's contents page and sets the container name in session storage.   

`renameContainer(index: number)`: Opens a dialog to rename the container.

**Note**: The ContainerComponent depends on the ContainerCardPageComponent and the Router from @angular/router.



# Item Component
The ItemComponent displays an item card with a name and count, as well as options to rename or delete the item.

### Usage
Use this component by importing it and passing an Item object and its index as inputs.

`<app-item [item]="item" [index]="i"></app-item>`
### Inputs
**item**: An Item object with the following properties:
* ItemID: A unique number identifying the item.
* User: The user who added the item.
* ItemName: The name of the item.
* LocID: The location ID of the container that the item is stored in.
* Count: The number of items in the container.  

**index**: The index of the item in the array.

# Container Card Page Component
The Container Card Page Component is an Angular component that provides the functionality for displaying a container and its associated inventory. This component displays a toolbar with a logo, sign-out button, and navigation buttons. It also displays the container name and provides a search bar for filtering items. Additionally, users can add items or containers and edit the container name.

### Features
The Container Card Page Component has the following features:

* Displaying container and associated inventory
* Toolbar with navigation buttons and search bar
* Adding items or containers
* Editing container name
### Usage
The Container Card Page Component is used as follows:

`<app-container-card-page></app-container-card-page>`
### Dependencies
The Container Card Page Component depends on the following Angular modules:

* MatToolbarModule
* MatButtonModule
* MatIconModule
* MatGridListModule
* MatFormFieldModule
* MatInputModule
* MatDialogModule
* HttpClientModule
* ActivatedRoute
* Router
* ChangeDetectorRef
* AuthService
* Location


### Inputs
**container**: Container: The container to display  
**index**: number: The index of the container


### Methods
`backClicked()`: Navigates back to the previous page.  
`logOut()`: Logs the user out of the application.  
`getInventory()`: Retrieves the inventory for the container.  
`createContainer(newName: string)`: Creates a new container with the given name.

# Home Component
The HomeComponent displays the home page of the application. It consists of a toolbar with navigation links and a content section containing a title, a description, and a call-to-action button. The component uses the AuthService service to determine whether a user is logged in or not and displays different toolbar options depending on the user's authentication status.

### Functionality
The HomeComponent has the following functionality:

* Checks whether the user is logged in or not using the loggedIn() method of the AuthService.
* Displays a toolbar with navigation links and a call-to-action button.
* If the user is logged in, the toolbar displays options to sign out and access the user's inventory.
* If the user is not logged in, the toolbar displays options to login or sign up.
* Displays a title and a description in the content section.
* Displays a call-to-action button that directs the user to the sign-up page.
### Usage
To use the HomeComponent, add the following selector to the HTML template:

`<app-home></app-home>`


# Confirm Dialog Component
The Confirm Dialog component is a dialog box that displays a confirmation message to the user before proceeding with a critical action, such as deleting data. It is implemented using Angular Material Dialog and allows the user to either confirm or cancel the action.

### Usage
To use the Confirm Dialog component, import it into your module and include it in your component. Then, use the MatDialog service to open the dialog and pass the required data as input to the component.

### Component Properties
The Confirm Dialog component has two properties:

* dialogRef: A reference to the dialog box itself.
* data: The data passed to the dialog box, which includes the name of the item being deleted.
### Template
The Confirm Dialog component template contains a title, a message, and two buttons: a "Cancel" button and a "Delete" button. The "Cancel" button dismisses the dialog without performing the action, while the "Delete" button confirms the action and closes the dialog.

### Example usage:

`<button mat-raised-button color="warn" (click)="openConfirmDialog()">Delete Item</button>`


# Dialog Component
The DialogComponent is a reusable component used to create a dialog window that allows the user to add containers. It is used in the application to provide a form for adding a new container to the inventory.

### Inputs
The DialogComponent takes in the following inputs:

**data**: An object containing the name and description properties, used to prepopulate the form with existing data.
### Outputs
The DialogComponent emits the following outputs:

`onNoClick()`: This method is called when the user clicks the cancel button or closes the dialog.
### Template
The template for the DialogComponent includes the following:

* mat-dialog-title: Displays the title of the dialog.
* mat-dialog-content: Displays the form fields for the container's name and description.
* mat-dialog-actions: Displays the actions that the user can take, including the cancel and save buttons.


# InvContainer Component
The InvContainerComponent is a child component of InventoryPageComponent in an Angular application. It takes in a container object with LocID, Name, and ParentID properties as input, and displays them in a Material Card UI.

### Properties
**container**: An object that contains the properties LocID, Name, and ParentID. It is passed as an input to the component.

**index**: A number representing the index of the container in the parent array. It is passed as an input to the component.

### Methods
`deleteContainer(index: number)`: Method that opens a confirm dialog box to delete the container. It takes the index of the container as an input.

`seeInside(id: number)`: Method that sets the containerName in the session storage and navigates to the container's inside view. It takes the LocID of the container as an input.

`renameContainer(index: number)`: Method that opens a rename dialog box to rename the container. It takes the index of the container as an input.

# Item Dialog Component
The Item Dialog Component is a dialog box that allows the user to add an item to a container. It displays a form with two fields: name and count. The user can enter the name and count of the item they want to add, and then click the "Save" button to add it to the container.

### Inputs
**data**: an object containing the initial values of the name and count fields in the form.
### Methods
`onNoClick()`: a method that closes the dialog box when the "Cancel" button is clicked.
### Template
The template of this component displays a form with two fields for the name and count of the item. It also has a "Cancel" button and a "Save" button. When the user clicks the "Save" button, the dialog box is closed and the data entered in the form is returned to the calling component.

# Rename Dialog Component
The Rename Dialog Component is responsible for displaying a dialog box that allows the user to rename an item.

### Properties
This component has the following properties:

**data**: an object that contains the name of the item to be renamed.
### Methods
This component has the following methods:

`cancel()`: closes the dialog box without renaming the item.
`rename()`: renames the item and closes the dialog box.
### Template
The template for this component includes a form with a single input field where the user can enter the new name for the item. The dialog box also includes a Cancel button, which closes the dialog box without renaming the item, and a Rename button, which renames the item and closes the dialog box.

# Inventory Page Component
The Inventory Page Component is an Angular component that displays a list of containers and their items in a user's inventory. This component interacts with a backend API using HTTP requests to retrieve, create, rename, and delete containers.

### Functionality
* Displays a list of containers and their items in a user's inventory.
* Allows users to create new containers by clicking on the "Create Container" button.
* Allows users to rename a container by clicking on the container's name and entering a new name in the rename dialog.
* Allows users to delete a container by clicking on the trash icon next to the container's name.
* Allows users to search for specific items in their inventory by entering a search query in the search bar.
### Dependencies
* @angular/core
* @angular/material/dialog
* ../auth.service
* @angular/common/http
* @angular/router
### Interfaces
**Item**: Defines the structure of an inventory item.
**Container**: Defines the structure of a container.
### Methods
* `getInventory()`: Retrieves the user's inventory from the backend API and updates the containers array.
* `createContainer(newName: string)`: Sends a HTTP POST request to the backend API to create a new container with the specified name.
* `logOut()`: Logs the user out of the application.
* `openDialog()`: Opens the create container dialog when the "Create Container" button is clicked.
* `removeContainer(index: number)`: Sends a HTTP DELETE request to the backend API to delete the container at the specified index.
* `openConfirmDialog(index: number)`: Opens the confirmation dialog when the trash icon next to a container's name is clicked.
* `openRenameDialog(index: number)`: Opens the rename dialog when a container's name is clicked.
* `renameContainer(index: number, newName: string)`: Sends a HTTP PUT request to the backend API to rename the container at the specified index.
* `onSubmit()`: Navigates to the search page and passes the search query as a query parameter.


# Login Page Component
The LoginPageComponent is an Angular component that represents the login page of the application. It allows users to enter their username and password to log in to the system. The component is responsible for validating the user's credentials and redirecting them to the appropriate page based on their login status.

### Dependencies
The LoginPageComponent has the following dependencies:

**AuthService**: This service provides authentication functionality and allows the component to validate user credentials.

**Router**: This service provides navigation functionality and allows the component to redirect users to the appropriate page after login.

### Properties
The LoginPageComponent has the following properties:

**username**: A string that represents the user's username.

**password**: A string that represents the user's password.

### Methods
The LoginPageComponent has the following methods:

`onSubmit()`: This method is called when the user submits their login information. It validates the user's credentials and redirects them to the appropriate page based on their login status.
### Template
The LoginPageComponent template includes a login form with the following fields:

* Username input field
* Password input field
* Submit button
It also includes a navigation bar at the top of the page with links to the home page, about page, and sign-up page.

# Search Item Component
The Search Item Component is a reusable Angular component that displays information about an inventory item, including its name and location.

### Inputs
**item**: An object that represents the item being displayed, with properties including ItemID, User, ItemName, LocID, and Count.
**index**: An optional index number used to uniquely identify the component instance when it is used in a list or array.

### Methods
`ngOnInit()`: A lifecycle hook that initializes the component and calls the getContainerName() method.
`getContainerName()`: Makes a GET request to the server to retrieve the name of the container where the item is located using the LocID property of the item object.
### Template
The template for this component consists of a material card that displays the ItemName and locationName properties of the item object. The locationName is obtained by calling the getContainerName() method to fetch the container name from the server.

# Search Component
The Search Component is an Angular component that provides search functionality for items in a user's inventory. It allows users to search for items by name and displays the search results in a grid format.

### Features
* Search for items by name
* Display search results in a grid format

### Dependencies
* @angular/core
* @angular/router
* @angular/common/http
* @angular/common
* @angular/material

### Properties
* query: The search query entered by the user.
* queryValue: The current value of the search query.
* results: An array of search results.
### Methods
* `ngOnInit()`: Initializes the component and checks if a search query was passed as a query parameter.
* `onSubmit()`: Submits the search query and navigates to the search page.
* `backClicked()`: Navigates back to the previous page.
* `logOut()`: Logs out the user.
* `search()`: Performs a search for items based on the search query.

# Sign Up Page Component
The SignUpPageComponent is an Angular component that allows users to sign up for the application. It consists of a form that takes in the user's desired username, password, and password confirmation. When the form is submitted, the onSubmit() method is called. If the passwords entered do not match, an error message is logged and the submission is halted. If the submission is successful, the user is redirected to the inventory page.

The component also contains a toolbar with links to the home, about, and login pages, as well as a button to navigate to the sign-up page.

### Properties
* username: string: A string representing the user's desired username.
* password: string: A string representing the user's desired password.
* password_confirmation: string: A string representing the user's password confirmation.
### Methods
`onSubmit()`: Called when the form is submitted. Checks if the entered passwords match and submits the user data to the server for sign-up. Redirects to the inventory page upon successful sign-up.

# Auth Guard
This component is an Angular service that implements the CanActivate interface to prevent unauthenticated users from accessing specific routes. It checks if the user is authenticated by calling the isAuthenticated() method of the AuthService. If the user is not authenticated, it redirects them to the login page and stores the current URL for redirection after successful login.

This component uses the HttpClient to send HTTP requests to the server for user authentication. If the server responds with a valid token, the user is authenticated, and the token is stored in the local storage for future use. If the user tries to access a route that requires authentication without being logged in, this component routes them to the login page.

# Auth Service
The Auth Service is responsible for handling user authentication and authorization.

### Properties
* isLoggedIn: a boolean indicating whether a user is currently logged in or not
* token: a string representing the authentication token for the current user
* rootloc: a number representing the root location of the current user
* redirectUrl: a string representing the URL the user will be redirected to after logging in
### Methods
* `signup(user: newUser)`: Observable<boolean> - registers a new user with the system and returns an Observable that resolves to a boolean indicating whether the signup was successful or not
* `login(user: user)` - logs a user into the system
* `loginSuccess()` - sets the isLoggedIn property to true
* `logout()` - logs a user out of the system
* `isAuthenticated()`: boolean - returns a boolean indicating whether a user is currently authenticated or not
* `getToken()`: string - returns the current authentication token for the user