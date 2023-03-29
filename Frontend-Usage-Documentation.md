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