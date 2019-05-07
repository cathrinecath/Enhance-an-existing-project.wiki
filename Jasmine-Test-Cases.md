<h2>Controller</h2>
<p><strong>Should show entries on start-up</strong> <i>line #62</i> <br />
Making a new variable, setting the view and expecting it to show in the view.</p>

<h2>Routing</h2>
<p>should show all entries without a route <br />
should show all entries without "all" route <br />

<strong>should show active entries</strong> <i> line #92</i> <br />
Making a new variable with tittle and false completed property, set up the model, directing the view to active, and expect it to show the entries.<br /> <br />
<strong>should show completed entries</strong> <i>line #102</i><br />
Making a new variable with tittle and true as completed property, set up the model, direct the view to completed and lastly expect it to show the entries in view.<br /><br />

Should show the content block when todos exists<br />
Should hide the content block when no todos exists<br />
should check the toggle all button, if all todos are completed<br />
should set the "clear completed" button<br />
<strong>should highlight "All" filter by default</strong> <i>line #155</i><br />
Making two variables, both with the same information except their titles which are written with their respective variable names and a completion status which are set to true and false for the other one. Set up the model and expect both of them to be filtered.<br /> <br />
<strong>should highlight "active" filter when switching to active view</strong> <i>line #92</i><br />
	//try with the complition as true which should return false in the system
</p>

<h2>toggle all</h2>
<p><strong>should toggle all todos to completed</strong> <i>line #179</i> <br />
Creating a variable with the completion as false, set up the model as well as the view, trigger the completion as to true and expect the result to return true.<br /><br />
<strong>should update the view </strong> <i>line #191</i></p>
	

<h2>new todo</h2>
<p>should add a new todo to the model<br />
should add a new todo to the view<br />
should clear the input field when a new todo is added</p>

<h2>element removal</h2>
<p>should remove an entry from the model <br />
should remove an entry from the view <br />
should update the element count</p>

<h2>remove completed</h2>
<p>should remove a complete entry from the model <br />
should remove a complete entry from the view</p>

<h2>element complete toggle</h2>
<p>should update the model <br />
should update the view</p>

<h2>edit item</h2>
<p>should switch to edit mode<br />
should leave edit mode on done <br />
should persist the changes on done <br />
should remove the element from the model when persisting an empty title <br />
should remove the element from the view when persisting an empty title <br />
should leave edit model on cancel <br />
should not persist the changes on cancel</p>
