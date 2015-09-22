## Abstract class and Interface

1. Abstract classes are like regular classes with data and methods, but you cannot create instances of abstract classes using the new operator. 
2. An abstract method cannot be contained in a nonabstract class. If a subclass of an abstract superclass does not implement all the inherited abstract methods of the superclass, the subclass must be defined abstract. 
3. A class that contains abstract methods must be abstract. However, it is possible to define an abstract class that contains no abstract methods. 
4. A subclass can be abstract even if its superclass is concrete. 
5. An interface is a classlike construct that contains only constants and abstract methods. In many ways, an interface is similar to an abstract class, but an abstract class can contain constants and abstract methods as well as variables and concrete methods. 
6. An interface is treated like a special class in Java. Each interface is compiled into a separate bytecode file, just like a regular class. 
7. The java.lang.Comparable interface defines the compareTo method. Many classes in the Java library implement Comparable. 
8. The java.lang.Cloneable interface is a marker interface. An object of the class that implements the Cloneable interface is cloneable. 
9. A class can extend only one superclass but can implement one or more interfaces. 
10. An interface can extend one or more interfaces. 
11. Many Java methods require the use of objects as arguments. Java offers a convenient way to incorporate, or wrap, a primitive data type into an object (e.g., wrapping int into the Integer class, and wrapping double into the Double class). The corresponding class is called a wrapper class. By using a wrapper object instead of a primitive data type variable, you can take advantage of generic programming. 
12. Java can automatically convert a primitive type value to its corresponding wrapper object in the context and vice versa. 
13. The BigInteger class is useful to compute and process integers of any size. The BigDecimal class can be used to compute and process floating-point numbers with any arbitrary precision.

#### keyword
abstract class/abstract method/ deep copy/interface/marker interface/multiple inheritance /sub interface /shallow copy / single inheritance /wrapper class