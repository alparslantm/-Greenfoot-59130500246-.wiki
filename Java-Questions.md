_**1. Why is Java called the “Platform Independent Programming Language”?**_
_**Ans:**_ 
 JVM is a process virtual machine that can execute Java bytecode. Each java source file is compiled into a bytecode file, and bytecode file will excuted by jvm. 

_**2. What is the difference between JDK and JRE?**_
_**Ans:**_ 
 JDK is a superset of JRE and contains everything what is in JRE,such as compilers and debuggers that is necessary for developement of applets and applications.On the other hand JRE provides the libraries . 


_**3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?**_
_**Ans:**_ 
  Boolean, byte, char, short, int, long, float, and double are the primitive data types supported by java.Autoboxing and Unboxing are generally created to convert primitive data types to Objects and reverse.


 **4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?**_
_**Ans:**_ 
public means that "main()" can called from anywhere."static" means here the "main()" doesn't belong to specific object and the method can be called without creating. 
  
_**5. Why can’t you access “non-static variables” in the “static” context?**_
_**Ans:**_  
The static variables don't belong to any particular instance of the class, and a static method  is created a class while it's loaded.

_**6. What is a constructor? What does a “default constructor” look like?**_
_**Ans:**_ 
  A default constructor is constructor can be called with empty parameter or without no argument.

_**7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?**_
_**Ans:**_ 
 The new String("CSC105") will create new instance of String object.String s2 will reuse it string pool if it's possible.

_**8. What is the difference between the “==” operator and the “equals” method?**_
_**Ans:**_  
The equals() method compares the value inside String instances.On the other hand the"==" operator compares the value of two object references.

_**9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?**_
_**Ans:**_ 
  String is changeless(once we created can not be changed )object.On the other hand StringBuffer is mutable means one can change the value of the object .StringBuilder is also same as the StringBuffer, but the main difference between the StringBuffer and StringBuilder is that StringBuilder isn't run safely. 
StringBuilder is fast as but it isn't run safely .   

_**10. What is the difference between the “final” keyword and the “finally” keyword?**_
_**Ans:**_ 
  final keyword is used as a class,method or variable it can not be inherited.The finally keyword is used to run a important code.

_****11. What are Java’s “enum” classes?****_
_****Ans:** **_
An enum type is a special data type that a variable to be a set of predefined constants and also the variable must be equal to one of the values that predefined for it. For instance compass directions,the days of the week,kg in pound,  cm in a feet and etc.

_**12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?**_
_**Ans:**_
  The basic “Interfaces” are Set, List, Queue, Deque and Map.
