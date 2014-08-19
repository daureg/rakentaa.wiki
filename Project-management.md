## Iterative implementation
We decided to implement the game iteratively, meaning that we want to be able to quickly present a very simple proof of concept that we will improve later on. 

The project will therefore be split in several sprints lasting 1-2 weeks, in the end of which we will test the result and determine what to implement and improve next.

Iteration description will be created as GitHub milestones, each one describing what is expected for each sprint.

## Issues
A new issue shall be created for each new feature/defect, and when a developer is ready to work on it, it shall assign it to himself, and add "In Development" the label to it. This is allowing the team to know who is doing what at any time. 

A feature issue may contain 3 parts:
* Description: explain with words what is expected from the feature
* Tasks: a list todos for this feature
* Dependency (optionnal): a list of dependant issues (referenced with #<Number>)

A defect issue may contain one part:
* Description: steps to reproduce the defect

The work done on any issue shall be committed using the following format:
* **FE \#\<Number> \<Description>** for features
* **DE \#\<Number> \<Description>** for defects

When the story is ready to be reviewed, replace the "In Development" label by "In Code Review", and so on until the state of the story is "Done" or "Blocked".
