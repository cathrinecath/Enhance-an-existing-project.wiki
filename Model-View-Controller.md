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
