# Welcome!
This project, `CommandBasedFTC_SDK`, is a replication of FRC's Command-Based framework. After participating in a Ri3D event at the University of Michigan, I experienced, for the first time, the Command-based framework, so I decided to write on for Java.

All codes of `CommandBasedFTC` are inside the `TeamCode` folder, namely inside the `org.commandftc` package. Though this framework has aimed to abstract away as many things as possible (so that programmers can focus on directly interacting with robots, instead of concerning about controlling the loops, etc), I learned a lot about programming just copying and improvising the source code of FRC. I recommend everyone to take a look at the source code (mine or the FRC code).

# What's Command-based Programming?
Command-based programming is a design pattern that is an example of "declarative programming." In declarative programming, the emphasis is placed on what the program ought to do, rather than how the program ought to do it. Thus, the command-based libraries allow users to define desired robot behaviors while minimizing the amount of iteration-by-iteration robot logic that they must write.

For example, instead of having to worry about processing button presses, we tell the program, "I want this to be done when this button is pressed" and the program figures out how to link the button and the command together. For example, 
```
myButton.whileHeld(intake::run);
```
tells the program, "whenever `myButton` is pressed and held, you should call the `run` method of the `intake` object". The program listens to whether `myButton` is pressed, and decides when it is appropriate to fire up the `run` method.

# Credits
Many of documentation here has been inspired by WPILIB's documentation. 

The entire project has been inspired by WPILIB's FRC framework.