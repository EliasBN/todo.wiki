This part of the wiki describes how to contribute to this project and what standards should be followed. Changes or suggestions should be uploaded to their respective branch and will be evaluated before being implemented. It's expected that you've already read [Getting Started](https://github.com/EliasBN/todo/wiki). 


# How to contribute

If you want to contribute to our project, there are a few key principles to keep in mind. First of all, for those who don't know how, we'll go through how you actually contribute to a project like this one.   
1. Make a clone of the repository (explained in both front, and backend guides).
2. Write your suggested change
3. Submit a pull request to our experimental branch.
4. At least two people must accept your changes. If any questions or comments are raised, then the request must be fixed before being added to the main repo. 
5. That's it! Thank you very much for your contribution. 

## Standards

To make sure every submission to the project is somewhat similar, there are a few standards that must be abided by. 
* Use some sort of JSLint. We recommend Prettier. 
* If contributing to the frontend application, make sure to follow the React container pattern. This can be explored further with this article: https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0
* Remember to include comments where they're needed. This could for example be any place where the codes purpose is not immediately obvious.  
   
There are also some general standards that everyone should always keep in mind:  
* Low degree of code duplication
* Low degree of coupling
* High degree of cohesion
* Remember that every commit should have a clear description and title!


## Branches explained
In this repository there are different types of branches. The main ones are:
1. Master branch
2. Development branch
3. Experimental branch
4. Frontend branch

The master branch contains the main build of the current system, and is supposed to always be in working order.

The development branch is the branch where properly tested features from the experimental branch is moved. These should be in working order.

The experimental branch is where new features that are not properly tested are added. These can be more volatile, and are kept in the experimental branch as a safe-guard. It is not before these are properly tested and reviewed that they get moved to development.

The frontend branch is a whole other branch that is supposed to only contain the current master branch version of a frontend.  So that one could make another version of the todo-list with another backend. This would become obsolute in the event that we move the two different applications to two different repos. 


## Issues
If you find something in the code or functionality that is lacking, feel free to include this as an issue. These should be kept consise, but remember to include a good description including the steps required to reproduce the issue, if needed.  
You can find the issues [here](https://github.com/EliasBN/todo/issues) 


