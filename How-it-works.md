## MVC Framework
Todo app uses an MVC framework which stands for **Model** | **View** | **Controller**.<br><br>
The **Model-View-Controller** (MVC) is an architectural pattern that separates an application into three main logical components: the **model**, the **view**, and the **controller**. Each of these components are built to handle specific development aspects of an application. MVC is one of the most frequently used industry-standard web development framework to create scalable and extensible projects.
<br>
![MVC diagram](https://github.com/stephenshields/todo/blob/master/docImages/mvc.jpg)
<br>
### Model
The **Model** manages the data of the application. It receives and handles the User requests using **CRUD** operations (Create, Read, Update and Delete). This application uses local storage to store data.

### View
The **View** is the display that the User sees. It includes all the UI components such as text boxes, dropdowns, etc. that the final user interacts with.

### Controller
The **Controller** responds to the user input from **View** and performs interactions with **Model**. It also reads data from the **Model** and passes it to the **view**.