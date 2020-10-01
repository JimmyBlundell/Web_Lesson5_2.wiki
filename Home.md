Welcome to the Web_Lesson5_2 wiki!

In this lesson, we learned some Angular basics and were tasked with creating both a ToDo list and a countdown timer.

For this first section, I will be covering my ToDo List Application.

Here is a basic image of my homescreen:
![home-page](https://github.com/JimmyBlundell/Web_Lesson5_2/blob/master/screenshots/todo-home.png)
I added an input box where the user will input a new task, and then an "add" button with a custom icon for the user to add that task to the todo list. 

Next, here is an example after the user adds tasks to the list:
![list-with-tasks](https://github.com/JimmyBlundell/Web_Lesson5_2/blob/master/screenshots/todo-withitems.png)
The tasks all align neatly in a row with the task text aligned to the left (with a checkbox that denotes whether it is complete or not) and the "delete" button aligned to the right.

Here is an example of a user marking some of the items complete:
![complete-items](https://github.com/JimmyBlundell/Web_Lesson5_2/blob/master/screenshots/todo-completeditems.png)
When marking an item complete, the unchecked icon changes to a checked icon and the text changes color to a light green and is marked through (clearly marking the item as complete).

Lastly, for removing items- using the same list, I removed the middle two items and was left with this result:
![deleted-items](https://github.com/JimmyBlundell/Web_Lesson5_2/blob/master/screenshots/todo-deleteditems.png)
Angular dynamically tracks the index at which I am selecting when I delete an item and splices that item out of the index.

