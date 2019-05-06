<h1>TODO Web Application</h1>
<h2>Summary</h2>
<p>The ToDo web application is a simple and easy to use browser based on the user activity making a list out if it, built with HTML5, CSS3 and JavaScript. It uses a Model View Controller (MVC) structure and was developed using a Test Driven Development (TDD) approach with the Jasmine framework test cases.
</p>

<h2>Feature ToDoList app </h2>
<p>
Our ToDo list app offer a clean look, easy to use app. The main feature allows the user to add a list of activities. Upon adding, the list can also be edited by double-click, it also provides a remove button on the right hand side when hover. A list can also be completed with the button provided on the left hand side. If user wish for more than one list completion, the user can either manually select the list one by one or select all button is provided on the left side of the type box. Click the button again to toggle the selection. <br />
The app also provide 3 different status for the user, these are located on the lowest list. The user can view all of the list whether those are completed or not in 'All' status view. 'Active' is only for the list which is still need to be done, and 'Completed' is for the list in which the activity has been completed.
</p>

<h2>Model View Controller (MVC) Structure and each files details</h2>
<p>Model-view-Controller usually known as MVC is an architectural pattern commonly use in developing user interfaces that divides an application in to three parts.
As a basic, The user uses controller to manipulates the model, then the model updates the view, which is what the user see.
<br />
However, in our App, There are some different steps happening, the process is as follow :
User uses the controller to manipulates the model, model then updates/read the information from store which acts as a database , then it give back the information to model and then pass the value down to template and updates the view.<p>

<p><strong>Below is the list of those files and their responsibilities :</strong><br />
<strong><i>app.js</i></strong><br />
The main file which calls other files to make the program work. It contains controller.js, model.js, view.js, store.js and template.js as well as function for creating a new to do list.

<strong><i>view.js<i/></strong><br />
To simply put, View is what the user see. It binds the handler, passing value to template, and renders the view such as 

<strong><i>controller.js</i></strong><br />
Takes a model and view acts as a controller between them. Overall this file acts as an action handler. As a handler, it holds the feature of adding a new todo, edit the list, confirmation and cancellation, removing the list, toggling the list, removing completed list and toggle all list at once. Aside from this, It can set the view to which status list that the user desire.

<strong><i>model.js</i></strong><br />
Creates a model and updates or add the information to the storage. It contains the function of creating a new model, find and returning the model from storage, updates, remove a model, removing all models from storage, and counting the list.

<strong><i>store.js</i></strong><br />
This file acts as a database for the site. It could create a new item, find the item, retrieve all the data, save and remove data as well as dropping all the storage.

<strong><i>template.js</i></strong><br />
This file is a template which is a structure for the html that is used a couple of times.

<strong><i>helpers.js</i></strong><br />
As the name suggested, this file is helping the other files to make things easier, to explain it more cleary, a short hand of making a query.</p>

