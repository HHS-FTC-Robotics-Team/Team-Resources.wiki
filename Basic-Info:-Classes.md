# Object-Oriented Programming Basics

**Java** is an *object-oriented* language, meaning that it uses a data storage paradigm that uses **objects** and **classes**. These structures are fundamental to creating efficient, reusable code. Below you'll find some basic information on how classes work in Java, and some examples of how to incorporate them into your Operational Modes.

# Overview: Objects

**Objects** are data structures that store lots of different kinds of information. You can think about a programming object the same way you might think of an object in real life: for example, a lamp. A lamp has attributes; size, number of light bulbs, and also a state: on or off. Each `Lamp` object has different values for these attributes; some are tall, some are short, some are on, some are off. What they have in *common* is that each has the same attributes (not the same values).

# Classes

**Classes** are templates for creating objects. A `Lamp` class declares what attributes lamps have, and enforces that organization. If we were to make a `Lamp` class in Java, it might look something like this:

```java
public class Lamp {
  // First, you declare the attributes all lamps should have
  public double size;
  public int bulbs;
  public boolean lit;

  // Then, create a function that specifies how to create a lamp object (called a *constructor*):
  public Lamp(double startSize, int startBulbs) {
    size = startSize;
    bulbs = startBulbs;
    lit = false;  // All lamps start unlit
  }
}
```

Classes can also store **methods**. Methods are functions that change the attributes of objects. Let's say that we want a function that will turn the lamp on. That's a good example of a **method**: we want to change the `lit` attribute of our `Lamp` object from `false` to `true`.

Here's what declaring a `method` looks like for our `Lamp` example:

```java
public class Lamp {
  // Attributes
  public double size;
  public int bulbs;
  public boolean lit;

  // Constructor
  public Lamp(double startSize, int startBulbs) {
    size = startSize;
    bulbs = startBulbs;
    lit = false;  // All lamps start unlit
  }

  // A method to change the `lit` attribute
  public void on() {
    lit = true; // Change the `lit` attribute to true if the method is called
  }

  // A method to turn the light off
  public void off() {
    lit = false;
  }

  // A method to get the state of the lamp, on or off
  public boolean getLit() {
    return lit // Return the value of the `lit` attribute, true or false (boolean)
  }
}
```

# Objects: Examples

Now let's return to objects. The `Lamp` class is a template for creating `Lamp` objects. To create a `Lamp` object, all you need to do is call the `Lamp` constructor and store the object in a data structure:

```java
Lamp newLamp = new Lamp(5, 2); // Create a lamp that is 5 units tall with 2 bulbs
```

This code is a little bit confusing because it uses the word "lamp" a lot. Here's how it works.

The first `Lamp` is actually declaring the `type` of the variable you are creating. The variable `newLamp` is storing the lamp object, and it's `type` (as opposed to `int`, `double`, `char`, etc.) is `Lamp`. The program knows that `Lamp` is a type because the `Lamp` class has **registered** with the program.

`newLamp` is the name of the `Lamp` object we are creating. The function on the other side of the `=` is the **constructor**. `new Lamp()` returns a `Lamp` object. The parameters we are passing are in the constructor (below code is copied from above):

```java
public Lamp(double startSize, int startBulbs)
```

We are creating a `Lamp` object with `size = 5` and `bulbs = 2` when we call `new Lamp(5, 2)`.

To turn the `newLamp` on, we need to call the `on()` method:

```java
newLamp.on();
```

Here's an example of some code and it's output:

| Code | Output |
| ---- | ------ |
|```java
Lamp newLamp = new Lamp(5, 2);
boolean state = newLamp.getLit();
print(state);
newLamp.on();
print(state);
newLamp.off();
print(state);
```
| ```
false
true
false
```
|