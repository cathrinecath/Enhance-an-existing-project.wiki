<p><i>There are three bugs in our ToDoList web App.</i></p>
<p><strong>The first problem</strong> of the app fails to add an item list can be found on <i>controller.js</i> file in <i>line #95</i>.<br />
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/before%20-%20controller.png" alt="controller_before"/><br />
This issue could be fixed by correcting a typographical error.<br />
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/fixed%20-%20controller.png" alt="controller_fixed"/>
</p>
<p><strong>The second error</strong> falls in the ID generator which is located in <i>store.js</i>.The whole block of code <i>starts from line #77 ends in line #114</i>. Based on the code, there is a chance that it can generate an multiple same ID where ID should be unique. The code can be view as below:<br />
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/before%20-%20store.png" alt="store_before"/><br />
This issue could be fixed by making the ID unique. Assigning date and time as a variable , then concatenate the results in the generated ID then update it. The code can be view as follow :<br />
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/fixed%20-%20store.png" alt="store_fixed"/>
</p>

<p><strong>The third error</strong> falls in the toggle-all button which was not functional properly, located in the <i>HTML</i> file in <i>line #16</i>.<br />
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/before%20-%20html.png" alt="html_before"/><br />
This issue can be fixed by adding an ID. <br />
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/fixed%20-%20html.png" alt="html_fixed"/>
</p>
