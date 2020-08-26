## MVC Framework
Todo app uses an MVC framework which stands for **Model** | **View** | **Controller**.<br><br>
The **Model-View-Controller** (MVC) is an architectural pattern that separates an application into three main logical components: the **model**, the **view**, and the **controller**. Each of these components are built to handle specific development aspects of an application. MVC is one of the most frequently used industry-standard web development framework to create scalable and extensible projects.
<br><br>
![MVC diagram](https://github.com/stephenshields/todo/blob/master/docImages/mvc.jpg)
<br><br>
### Model
The **Model** manages the data of the application. It receives and handles the User requests using **CRUD** operations (Create, Read, Update and Delete). This application uses local storage to store data.

### View
The **View** is the display that the User sees. It includes all the UI components such as text boxes, dropdowns, etc. that the final user interacts with.

### Controller
The **Controller** responds to the user input from **View** and performs interactions with **Model**. It also reads data from the **Model** and passes it to the **view**.

## Files
### HTML Files
_**Index.html**_ - Entry point and viewport to the application.

### CSS Files
_**Index.css**_ - Style sheet for the application.
_**base.css**_ - Additional CSS used by the template.js

### JS Files
_**app.js**_ - Initializes a new todo list.<br><br>
_**controller.js**_ - Takes the model and view and acts as the controller between them.<br><br>
_**helper.js**_ - Takes elements using CSS selectors and attaches Event listeners and handlers. <br><br>
_**model.js**_ - Creates a new Model instance and hooks up the storage.<br><br>
_**store.js**_ - Creates a new client-side storage object and will create an empty collection if no collection already exists.<br><br>
_**template.js**_ - Sets up defaults for all the Template methods such as a default template.<br><br>
_**view.js**_ - View that abstracts away the browser's DOM completely.<br>