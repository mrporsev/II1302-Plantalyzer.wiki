## Information
This page will contain information about the design & implementation for the project.

## Objectives
The aim of the approach being taken is to prevent potential merge conflicts in the version control and Github repository, as well as reducing the amount of errors occuring in the code. The development plan consists of approaches such as a flow chart, see 4. Selection of Practices, that should prevent each group member to accidentally be the reason of a merge conflict if followed properly. 

## Work approach for developers: 


![](https://media.discordapp.net/attachments/823886826431315999/836950712428396584/unknown.png?width=599&height=701)

## Summary of Approach
### Version Control
The group uses Git for version control when developing the project. The intended approach is that any developer within this project will create and work on their own personal branch. This branch will be merged on a specific given time given by the head of development. When a developer is done with its tasks for the specific working period, the developer will create a pull request for merging its current working branch with the main branch, that is, the branch that consists of the resulting project that will be deployed on Heroku. The pull requests are handled by the head of development (i.e, handling potential merge conflicts). 

### Components
The project development reduces the risk of merge conflicts by dividing the project into sections of components. For instance, the login section- and the sensor section its own components. The head of development starts with dividing the  project into sections of components. During the division, the head of development takes in consideration that some components will have to cooperate with each other. Each component is then assigned to one or more developer within this project. 

### Communication
To prevent risks such as merge conflicts and getting stuck too long on a task, it is recommended that each developer within this project uses the communication tools that has been chosen by the project leader. These communication tools that consist of the project groups Discord channel and Zoom must be used fully in order to achieve the goals of the development.

### Comments
Commenting and documenting each component of the project is required. Every developer needs to follow the same syntax for commenting. The one used for this project is the following:
```javascript
/**
* Insert comment here
* @param paramName Comment about parameter.
* @return Comment about return. 
* @throws ExceptionName Comment about exception thrown. 
*/
```

### Coding Conventions
Except commenting conventions, coding conventions that need to be followed are naming variables with  camel case which consists of naming variables without spaces or punctuation and indicating separation of words with a single capitalized letter. The first letter is however not capitalized. An example of a variable is:
```javascript
variableName = "some value";
```