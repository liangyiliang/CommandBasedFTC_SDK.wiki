# Introduction
Many times, we would find that writing an entire class for a simple command is too cumbersome. For example, for a command that only calls one method of a subsystem, writing an entire class would be wasteful of precious coding lines. Therefore, this framework has provided a few **inline commands** that allows us to declare a command as we use it.

# Functional programming
In traditional programming, we would tell computers all the instructions to complete a task, and the computer will perform the task according to the instructions. This is called _imperative programming_. Later, programmers realized that sometimes, programming not with instructions of how to do something, but with instructions on how to build _functions (methods)_ that perform tasks, is very valuable, and many functional programming languages came out (like Lisp). 

Java is one of the languages that supports functional programming, where functions / methods can be treated as an object instead of as an operation on a set of parameters. In Java, functions that don't return anything are represented as an object of the `Runnable` interface. Anything that implements that interface must implement the method `void run()` in which the programmer must specify what the function must do. There are three popular ways to declare a `Runnable`.

## "Decorating" a class
We can sort-of create an instance of an abstract class or an interface by "decorating" a class, i.e. filling-in what's missing (not implemented). For example, if `MyInterface` is an interface that has not implemented its `myMethod` method, then we can still create an object of it by doing the following:
```
MyInterface obj = new MyInterface() { // Without curly-braces, this line would be illegal.
    @Override
    public void myMethod() {
        // run some code here
        // Now this is 100% legal. We have created an instance of MyInterface that implements the `myMethod` method!
    }
};
```
Note that we are basically implementing an entire class inside the outer curly-braces. Indeed, we can put anything we would put into a class here. For example, we can have private fields, and access them from `myMethod()`. Moreover, it can get the value of what's outside of the class declaration. The following example demonstrates this behavior.

`Runnable` is an interface with an unimplemented `run()` method. Henceforth we just need to declare a `Runnable` object that implements `run()`, as follows:
```
int k = 100;
Runnable func = new Runnable() {
    private int myValue = 10;
    @Override
    public void run() {
        System.out.println(myValue + " " + k);
        myValue++;
    }
}
```
In this example, whenever we call `func.run()`, it will print `10 100`, `11 100`, `12 100`, ..., and so on.

## Lambda expressions
Implementing an entire class seems to also be wasteful, so there is another trick, called **lambda expressions** that evaluate to functions. Lambda expressions are supported by Java after Java 8 (which is why you would want Java 8 if you want to have full FRC experience in FTC).

The syntax of a lambda expression is `(<parameter list>) -> {<code segment>}` or `(<parameter list>) -> <code segment>` if `<code segment>` is one statement. Since `Runnable` represents functions with no parameters and no returns, we use `() -> {<code segment>}` and `() -> <code segment>` if `<code segment>` is one statement. Note that because lambda expressions don't have any places to store private variables, we can't put private variables and other things in lambda expressions, but we can still access things outside of the lambda expressions.

In specific, `() -> {<code>}` is equivalent to
```
new Runnable() {
    @Override
    public void run() {
        <code>
    }
}
```

Now, we can create something like this
```
int i = 30;
Runnable func = () -> {System.out.println(i);};
```
Whenever `func.run()` is executed, the console prints 30.

## Method reference operator
In Java, the **method reference operator** is `::` (double colon). Instead of calling the function (like what the `.` (dot) operator would do), `::` returns a method as an object. It can be applied on all sorts of things, from static methods to instance methods. If a function takes no parameters and returns nothing, the result type would be `Runnable`. 

For example, 
```
public class ClassA {
    public void myMethod() {
        System.out.println("Hello!");
    }
}

public class Main{
    public static void main(String[] args) {
        ClassA a = new ClassA();
        (a::myMethod).run();
    }
}
```
This code would output `Hello!`.

# Applications on Command-Based Programming
This framework has provided two inline commands to make use of functional programming. 
* `RunCommand` represents a command whose `isFinished()` always returns false - it never ends unless interrupted by the CommandScheduler.
* `InstantCommand` represents a command that only executes once.

Both commands' constructors take a `Runnable` and an arbitrary list of subsystems as requirements.
The two commands are both abstract, so we can use the skills above to construct them. For simplicity's sake, we are only going to demonstrate creating a `RunCommand` that calls the `raise()` function of an already-declared subsystem called `elev`.
Here it is.
```
Command raiseElev = new RunCommand(() -> elev.raise(), elev);
```
or 
```
Command raiseElev = new RunCommand(elev::raise, elev);
```
or
```
Command raiseElev = new RunCommand(
    new Runnable() {
        @Override
        public void run() {
            elev.raise();
        }
    }, elev
);
```
As you can see, lambda expressions and `::` operators are likely easier to use than "decorating" `Runnable`.

# Example: `elev`
Suppose we already have a subsystem called `elev`. We want the default command of `elev` to be its `stop()` method, while when we hold button `a` we want to call `raise()` method, and when we hold button `b` we want to call `lower()` method. If nothing is held, it calls the `stop()` method of `elev`.
To see learn more about gamepad buttons, go to the Gamepad page of this documentation. 
The correct code to assign these tasks is
```
// assume "elev" already done.
// assume gamepad 1 is named gp1
elev.setDefaultCommand(new RunCommand(elev::stop, elev));
gp1.a().whileHeld(new RunCommand(elev::raise, elev));
gp1.b().whileHeld(new RunCommand(elev::lower, elev));
```
That's it! You might wonder, since `RunCommand` runs forever, shouldn't it be keep calling `elev.raise()` even after we release button `a`? The trick is, `whileHeld` schedules a command when the button is held down (i.e. only the scheduled command, not the default command, runs), but when the button is released, it unschedules the command from the `CommandScheduler` (i.e. since the command is unscheduled, the default command runs.)

# Example `drivetrain`
Suppose we have a `dt` (drivetrain) that controls two motors, and has a `tankDrive(double lPower, double rPower)`, and we want the drivetrain to take gamepad inputs and drive the robot using the `tankDrive` method.
Note that lambda expressions can access things outside of the expressions. Therefore, we can simply have the following:
```
dt.setDefaultCommand(
    new RunCommand( () -> dt.tankDrive(-gp1.left_stick_y(), -gp1.right_stick_y() ),
    dt));
```
Here, the lambda expression inside `RunCommand` accesses the gamepad inputs. This `RunCommand` has been linked to the drivetrain, and whenever its `run()` method is called, it will always obtain the newest gamepad input. In other words, when we declare inline methods and use `-gp1.left_stick_y()` we are writing it as a call to the `left_stick_y()` method instead of simply evaluating the current `left_stick_y()` value when this inline method is first declared.

That's the beauty of functional programming.