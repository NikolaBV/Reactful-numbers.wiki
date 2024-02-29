State allows the interactivity in our React applications but the way we choose what is state and what is not is important.

## Find the minimal but complete representation of the UI state
Thinking of state as the minimal set of changing data that the app needs to remember. 
Thinking of all the pieces of data in the application we have to decide what is state and what is not.

# What likely isn't state:
  * It remains unchanged over time
  * It is passed from a parent via props
  * Can be computed based on existing state or props in the component

## Identifying where the state should be stored
To figure out which component should own what state we follow these steps:
  1. Identify every component that renders something based on that state
  2. Find their closest common parent component
  3. Decide where the state should live

It can either:
  * Put it directly into their common parent
  * Put the state into a component above the common parent
  * If you can't find a component where it makes sense to put the state in
    create a new component solely for holding the state and add it somewhere
    in the hierarchy above the common parent component.

## Inverse data flow
To allow user input to change the state you need to support a two way data flow -
Components deep in the hierarchy need to update the state upwards. 
--
The state is owned by the common parent component so the let the components
down from it update the state you have to pass as props the functions that set the state

## What comes next?

These wiki pages were a summarized version of the "Thinking in react" part of the React documentations.
Knowing everything I have listed what is next is to create the static page and than convert it to an
interactive one using state.