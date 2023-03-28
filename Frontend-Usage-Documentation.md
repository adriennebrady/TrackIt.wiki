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