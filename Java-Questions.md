_**1. Why is Java called the “Platform Independent Programming Language”?**_
_**Ans:**_ 
A Java virtual machine (JVM) is a process virtual machine that can execute Java bytecode. Each Java source file is compiled into a bytecode file, which is executed by the JVM. 

_**2. What is the difference between JDK and JRE?**_
_**Ans:**_ 
  JDK is a superset of JRE, and contains everything that is in JRE, plus tools such as the compilers and debuggers necessary for developing applets and applications. JRE provides the libraries, the Java Virtual Machine (JVM), and other components to run applets and applications written in the Java programming language

_**3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?**_
_**Ans:**_ 
  Boolean, byte, char, short, int, long, float, and double are the primitive data types supported by java.Autoboxing and unboxing is basically a feature to convert primitive data types to Objects and reverse. The entire process is done automatically by java run time environment. But care should be taken while implementing this feature otherwise it will have effect on application performance.

_**4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?**_
_**Ans:**_
  public" means that main() can be called from anywhere. "static" means that main() doesn't ... If we're just starting out, it's best to follow the mysterious incantation and static is a special [optional] keyword that indicates that this method can be called ... String[] args is a single parameter for the method.

_**5. Why can’t you access “non-static variables” in the “static” context?**_
_**Ans:**_
  First of all static variables do not belong to any particular instance of the class. ... A static method or variable is created at the time a class is loaded. A method or variable that is not declared as static is created only when the class is instantiated as an object for example by using the new operator.

_**6. What is a constructor? What does a “default constructor” look like?**_
_**Ans:**_ 
  A default constructor is constructor can be called without no argument(either defined with empty parameter).

_**7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?**_
_**Ans:**_ 
 The new String("CSC105") will create new instance of String object.String s2 will reuse it string pool if it's possible.

_**8. What is the difference between the “==” operator and the “equals” method?**_
_**Ans:**_ 
The equals() method compares the "value" inside String instances (on the heap) irrespective if the two object references refer to the same String instance or not.On the other hand, the "==" operator compares the value of two object references to see whether they refer to the same String instance.

_**9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?**_
_**Ans:**_ 
  String is immutable(once created can not be changed )object.The object created as a String is stored in the Constant String Pool.StringBuffer is mutable means one can change the value of the object . The object created through StringBuffer is stored in the heap . StringBuffer  has the same methods as the StringBuilder , but each method in StringBuffer is synchronized that is StringBuffer is thread safe . StringBuilder  is same as the StringBuffer , that is it stores the object in heap and it can also be modified . The main difference between the StringBuffer and StringBuilder is that StringBuilder is also not thread safe. 
StringBuilder is fast as it is not thread safe .   

_**10. What is the difference between the “final” keyword and the “finally” keyword?**_
_**Ans:**_ 
  final keyword is used as a class,method or variable it can not be inherited.The finally keyword is used to run a important code.

**11. What are Java’s “enum” classes?**
**Ans:** 
 An enum type is a special data type that enables for a variable to be a set of predefined constants. The variable must be equal to one of the values that have been predefined for it. Common examples include compass directions (values of NORTH, SOUTH, EAST, and WEST) and the days of the week.

_**12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?**_
_**Ans:**_
  The basic “Interfaces” are Set, List, Queue, Deque and Map.
