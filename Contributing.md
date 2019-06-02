This part of the wiki describes how to contribute to this project and what standards should be followed. Changes or suggestions should be uploaded to their respective branch and will be evaluated before being implemented.

# Branch
In this repository there are different type of branches:
1. Master branch
2. Development branch
3. Frontend branch

The master branch contains the main build of the current system, and is supposed to always be in working order.

The development branch is the branch where new features and experimental builds are pushed/pulled towards. 

The frontend branch is a whole other branch that is supposed to only contain the current master branch version of a frontend.  So that one could make another version of the todo-list with another backend.

# How to contribute

If you want to contribute, you can make your own branch from our master/development/frontend branch and if your contribution is up to standard and approved from our current collaborators it will get through.

## Standards

There are standards that are expected to be followed when contributing to Todo. The reviewers are excpeted to follow and check that the submitted code follows these standards.

* Class, method, variable names should be descriptive
* Class names should use camel case, first letter capitalized (e.g. ClassName)
* Low degree of code duplication
* Low degree of coupling
* High degree of cohesion




# How to contribute

If you want to contribute to our project, there are a few key principles to keep in mind. First of all, for those who don't know how, we'll go through how you actually contribute to a project like this one.   
1. Make a clone of the repository (explained in both front, and backend guides).
2. Write your suggested change
3. Submit a pull request to our experimental branch.
4. At least two people must accept your changes. If any questions or comments are raised, then the request must be fixed before being added to the main repo. 
5. That's it! Thank you very much for your contribution. 

## Coding Standards

To make sure every submission to the project is somewhat similar, there are a few standards that must be abided by. 
* Use some sort of JSLint. We recommend Prettier. 
* If contributing to the frontend application, make sure to follow the react container pattern. This can be explored further with this article: https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0
* Remember to include comments where they're needed. This could for example be any place where the codes purpose is not immediately obvious.  
   
There are also some general standards that everyone should always keep in mind  
* Low degree of code duplication
* Low degree of coupling
* High degree of cohesion

