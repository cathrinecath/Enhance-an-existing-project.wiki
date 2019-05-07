<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/Screenshot_2019-04-20%20Jasmine%20Spec%20Runner.png" alt="jasmine test cases result" />

<h2>Controller</h2>
<p><strong>Should show entries on start-up</strong> <i>line #62</i> <br />
Making a new variable, setting the view and expecting it to show in the view.</p>

<h2>Routing</h2>
<p><strong>Should show all entries without a route</strong> <br />
Creating a variable, set up model and view, and expect the view to show the entries.<br /><br />
<strong>Should show all entries without "all" route</strong> <br />
Creating a variable, set up model and view, and expect the view to show the entries.<br />

<strong>Should show active entries</strong> <i> line #92</i> <br />
Making a new variable with tittle and false completed property, set up the model, directing the view to active, and expect it to show the entries.<br />

<strong>Should show completed entries</strong> <i>line #102</i><br />
Making a new variable with tittle and true as completed property, set up the model, direct the view to completed and lastly expect it to show the entries in view.<br />

<strong>Should show the content block when todos exists</strong><br />
Set up the model with data provided and view, expect the render to be call with content block with the visibility to be true.<br />

<strong>Should hide the content block when no todos exists</strong><br />
Set up the model without any data given, set up the view, and expect the visibility to be false.<br />

<strong>Should check the toggle all button, if all todos are completed</strong><br />
Set up the model with the data given, set the view, expect it to be checked.<br />

<strong>Should set the "clear completed" button</strong><br />
Creating a variable with data given, set up the model and view, expect completed and visibility to be true.<br />

<strong>Should highlight "All" filter by default</strong> <i>line #155</i><br />
Set up a modal, set the route, the render method should be called when there is no filter selected<br />

<strong>Should highlight "active" filter when switching to active view</strong> <i>line #163</i><br />
Create a test modal, set to the active route and the render method should be called when the active 'filter' button is clicked.
</p>

<h2>Toggle all</h2>
<p><strong>Should toggle all todos to completed</strong> <i>line #172</i> <br />
Creating a variable with the completion as false, set up the model as well as the route, setting the completion as true when triggered and expect the list has been completed.<br />

<strong>Should update the view </strong> <i>line #184</i><br />
Creating a variable with the completion as false, set up the model as well as the route, when the toggle all button is clicked, it should trigger the completion value to be true, and the list should be completed.</p>

<h2>New todo</h2>
<p><strong>Should add a new todo to the model</strong> <i>line #199</i><br />
Creating a variable, set up the model and route, when triggered , a new list will be created in to the model by using model.create.<br />

<strong>Should add a new todo to the view</strong><br />
Set up model, set the route, reset the view and model, creating a fake data, as well as trigger the lisr, then expect it to show the list in the view with the completion as false.<br />

<strong>Should clear the input field when a new todo is added</strong><br />
Set the route, trigger the new list and expect it to be cleared.
</p>

<h2>Element Removal</h2>
<p><strong>Should remove an entry from the model</strong> <i>line #248</i><br />
Set up the model with data given, set the route, trigger the item remove with the given ID, then expect it to be removed from the model.<br />

<strong>Should remove an entry from the view</strong><br />
Set up the model with the data given, set the route, when the user wish to remove the item, item remove will be triggered and expect the list will be removed from the view.<br />

<strong>Should update the element count</strong><br />
Setting up model and route, when the item remove is triggered, expecting the element count reduced.
</p>

<h2>Remove Completed</h2>
<p><strong>Should remove a complete entry from the model</strong><br />
Set up model and route, when the button is triggered, expect the model read the list with the completion as true, then remove it.<br />

<strong>Should remove a complete entry from the view</strong><br />
Set up model and route, when the user triggers the button, expect the list to be removed from the view.<br />
</p>

<h2>Element Complete Toggle</h2>
<p><strong>should update the model</strong><br />
Set up the model with the given data completion as false and set the route, when the toggle is triggered, the list should be completed, and updates the model.<br />

<strong>Should update the view</strong><br />
Set up the model with the given data completion as true, set the route, when the user triggers the toggle button, the list should not be completed.<br />
</p>

<h2>Edit Item</h2>
<p><strong>Should Switch to Edit Mode</strong><br />
Set up the model with the given data, set the route, when the user double click, it should trigger and expect the list is in the edit mode.<br />

<strong>Should leave edit mode on done</strong><br />
Set up the model with the given data, set the route, when the user finished on edit and clicks the button, it should trigger and expect the view leaves the edit mode.<br />

<strong>Should persist the changes on done</strong><br />
Set up the model with the given data, set the route, when the user finished on edit and clicks the button, it should trigger and expect the the model to be updated with the new inputed value.<br />

<strong>Should remove the element from the model when persisting an empty title</strong><br />
Set up the model with the data given, set the view, triggering an a new edited value with a blank title, and expect it not to be logged in the model.<br />

<strong>Should remove the element from the view when persisting an empty title</strong><br />
Set up the model with the data given, set the view, triggering an a new edited value with a blank title, and expect it be removed from the view.<br />

<strong>Should leave edit model on cancel</strong> <br />
Set up model with the given value, set the view, when the user clicks the button it should triggers and cancel the edit, expect the the view leaves the edit mode.<br />

<strong>Should not persist the changes on cancel</strong>
Set up the model with the given data, set the route, when the button is clicked, it should trigger and expect the new value did not update anything to the model.<br />
</p>
