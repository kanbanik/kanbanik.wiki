Kanbanik looks simple at first but gives huge opportunities in designing workflows according to the particular needs of the team or integrating with other services. The problem is that kanbanik exposes only few simple features and the user has to combine them and use them in a way that they match his or her particular needs. 

This page will slowly be filled with tips which will give you an idea on how kanbanik can be used in different ways so you will be than able to use your own creativity to design your own workflow.

# Tip 1: Reference a Board from a Card 

Imagine you have a high level board with epics such as "Implement new UI" or "Integrate with third party service". This epics need to be broken up into smaller tasks. This smaller tasks may even be implemented by different teams. 
In order to keep a high level overview you could have a board which looks like this:

![High Level View](http://kanbanik.github.io/kanbanik/images/wiki/highLevel.png)

Each of this epics can than reference a particular board used to manage the team implementing it. This can be achieved by a using a _tag_ and the _make link_ feature:

1. click the "Make Link" picture next to the high level board name: ![Link Picture](http://kanbanik.github.io/kanbanik/images/wiki/linkImage.png)
2. bookmark the provided link - it looks like this http://your-url/#[{"bid":"575d5c1ce4b0e7b3afa290db"}]
3. this will do a server side filter showing only this particular board. Use this link to look at the high level board
4. create a low level board - may look like tihs: 
![Low Level Board](http://kanbanik.github.io/kanbanik/images/wiki/lowLevel.png)
5. copy the link to this board (using the same _make link_ feature).
6. now you need to wire the task from the high level board to the copied link. It can be done using the _tag_ feature
7. so, click edit task and in _tags_ part pick _new_. Fill the name in (for example Detailed Board in the example above) and paste the copied link to the low level board to the _on click url_ part. 
8. Save this task
9. After this you will have a task which has a tag shown with name "Detailed Board": ![Task With Link To Board](http://kanbanik.github.io/kanbanik/images/wiki/taskWithDetailedBoard.png). If clicked, a new tab with the detailed board will be shown.
10. This nesting can be done indefinitely. You can also use the permissions feature introduced in 1.0 to fine tune which team member is allowed to do what with the particular boards.