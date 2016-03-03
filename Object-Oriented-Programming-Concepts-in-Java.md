# All the things.
to write about:
* method overloading vs overriding
* exception handling
* aggregation
* polymorphism, types of polymorphism
* static and dynamic binding in Java
* static variables
* inner classes
* abstract class vs interface
* interfaces, also constructors in interfaces
* packages
* threads
* unit testing

already written about:
* encapsulation
* inheritance

## Objects
Objects are basically bundles of code, that often represent real-world objects.

A real-world example of an object would be a book. Objects have both state and behavior. The state of a book might include its title, its color, its weight, its genre, whether its open or closed. Its behavior might include opening multi-dimensional portals, or being read. 

Objects can also be inside of other objects.

Software objects store their states in fields, or variables, and their behavior in methods, or functions. Methods operate on objects and are the main way that objects communicate with each other. "Hiding internal state and requiring all interaction to be performed through an object's methods is known as **data encapsulation**" (http://docs.oracle.com/javase/tutorial/java/concepts/object.html)

## Classes
Classes are the blueprints that objects are created from. For example, you could have a class of objects known as kites, and then you could have your own specific kite, which would be an instance of that class of objects, and would be created from the kite class (the blueprint of a kite). Classes usually have fields, which represent the object's state, and methods.

## Inheritance
Inheritance is where classes can inherit states and behaviors from other classes. So, in our kite example, you could have a **superclass** called Kite which would have several **subclasses** representing different types of kites, such as SledKite, DiamondKite, BarnDoorKite and SodeKite. They would all share common states and properties inherited from Kite, which makes sense since they are all kites, but they would also each have their own additional properties specific to themselves. 

The syntax for this would be:

> `class DiamondKite extends Kite {`

>    `// New fields and methods for DiamondKite would go here`

> `}`

## Polymorphism

Polymorphism is "the ability of an object to take on many forms." (http://www.tutorialspoint.com/java/java_polymorphism.htm). 

Let's look at an example:

>       public interface Student{}
>       public class IntelligentLifeForm{}
>       public class Elf extends IntelligentLifeForm{}
>       public class ElfStudent extends Elf implements Student{}

So the Elf class is polymorphic, because it can pass multiple IS-A tests.

* An ElfStudent IS-A ElfStudent
* An ElfStudent IS-A Elf
* An Elf IS-A IntelligentLifeForm
* An Elf IS-A Student

Any class that can pass more than one IS-A test is polymorphic.

**method overloading** is another type of polymorphism. This is when two methods are named the same thing, but take in different parameters (of different type or number). This way, if a method is called with one set of parameters vs. another, we can respond appropriately. 

A relevant concept in polymorphism is **overriding methods**.
This is where a child class can override a method that is in its parent.  

## Interfaces

Interfaces provide a "promise".

An interface is a construct that represents a common supertype between several classes without code sharing. Classes can be treated similarly using interfacing. It looks like a class but contains method headers without bodies. The methods of an interface are called **abstract methods** because only their name, type, and protection level are declared. We don't specify _how_ they will be implemented.

The class promises to provide implementations of all the methods found in the interface. Classes that implement an interface form an **"is a" relationship**. An interface allows for polymorphic code to be written since it will handle objects from any class that implements it. An interface class cannot be instantiated.

The interface is like a parent type for the classes that implement it. Interfaces are good to use when no code is shared between classes (normally you might want to use a superclass). A class can only extend one superclass but can implement many interfaces. 

**Examples:**
* In real life: certification. For someone to be certified, they must demonstrate certain abilities of that profession. Employers can hire someone and know that they will be able to perform those duties. 
* A `Rectangle` class might implement a `Comparable` interface to indicate that `Rectangle` objects can be compared.

**How to create an interface:**
* Create a new file with the same name as the interface's name.
* Make a header like you would for a new `class` but type `interface` instead of `class`.
* Inside the interface, write headers for each method that you want to include. 
* Instead of using `{}` after your method header, place a `;` instead.

> `public interface <name> {`

> `// Example of format:`

> `public <type> <name> (<type> <name>, ... ,<type> name);`

> `// Example:`

> `public double getSize();`

> `}`

**How to connect a class to an interface:**
* Declare that the class "implements" the interface.
* Implement each of the interface's methods in the class.

Format:
> `public class <name> implements <interface> {`

> `. . .`

> `}`




 

## Protection levels (when and why to use different levels):
### Public
### Private
### Protected

## Threads

