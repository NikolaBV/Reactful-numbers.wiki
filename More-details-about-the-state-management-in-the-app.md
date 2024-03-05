# More details about the state management in the app



After identifying what is state and what is not and where to store it in our application it's time to implement it.



## What is state?
In this case, the only state (or the only thing the components have to remember) is the value of the input field in the ExpressionBox component



![image.png](https://eraser.imgix.net/workspaces/1N90wR6TFHEoIEPI3tr9/iGavD8fVMEPicnBCbeumVnFeUdy1/mpIETuQBBKMfYReeoeS6p.png?ixlib=js-3.7.0 "image.png")



## Where should it be stored?
All the data is being passed around between the ButtonBox and the ExpressionBox, they have one parent element which is the Calculator box so this is where the state is going to be stored. 



## Data flow


This simple diagram shows how the data flows between the components

![diagram-export-3-5-2024-2_03_15-PM.png](https://eraser.imgix.net/workspaces/1N90wR6TFHEoIEPI3tr9/iGavD8fVMEPicnBCbeumVnFeUdy1/WAweYUqTrRGLTFGk6O41_.png?ixlib=js-3.7.0 "diagram-export-3-5-2024-2_03_15-PM.png")



## Conclusions from the project
This project thought me the basics of dealing with state and passing props in React to achieve a dynamically rendered web applications. I also learned some of the fundamentals of Next.js while encountering some problems like the fact that you can't use state in a component that is not explicitly made a client component. I will proceed to more complicated full stack applications from this point forward, stay tuned!