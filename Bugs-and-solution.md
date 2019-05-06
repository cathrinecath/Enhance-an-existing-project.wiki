<p><i>There are three bugs in our ToDoList web App.</i></p>
<p>The problem of the app fails to add an item list can be found on controller.js file in line #95.
[photo]
This issue could be fixed by correcting a typographical error.
[photo]
</p>
The second error falls in the ID generator which is located in store.js .
The whole block of code starts from line #77 ends in line #114.
There is a chance that it could generate an multiple same ID where ID should be unique. The code can be view as below:
[photo]
This issue could be fixed by making the ID unique. Assigninng date and time as a variable , then concat the results in the generated ID then update it. The code can be view as follow :
[photo]

The third error falls in the toggle-all button which was not fuctional properly, located in the html file in line #16.
[photo]
This issue can be fixed by adding an id.
[photo]
