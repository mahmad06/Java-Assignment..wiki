    Modifiers in Java:t
      Java provides the number of access modifiers to set access level for class. Two types of modifiers in Java
      are:
       Types of modifiers:

    *  Access modifiers.
    *  Non Access Modifiers.
    
      1)	Access Control Modifier:
Java language has 4 access modifier to control access levels for classes, variable methods & constructors.
•	Default: It has scope only inside the same package.
•	Public: It‘s scope is visible everywhere.
•	Protected: It has scope within the package & all sub-classes.
•	Private: It has scope only within the classes.
2)	Non-Access Modifier:
•	These do not change the accessibility of variables & methods, but they provide them special properties.
•	There are five types of non-access modifier:
i)	Final
ii)	Static
iii)	Transient
iv)	Synchronized
v)	Volatile




Final Modifier:
Final modifier is used to declare a field as final.Final field must be initialized when it is declared. A class can be declared as final. A class declared as final cannot be inherited.
”Package is an example of  final class”.

Static Modifier:
Static modifier are used to create class variable and class methods. Static variables are defined as a class member that can be accessed without any object of that class.

Transient modifier:
When an instance variable is declared as transient, then its value doesn`t presist when an object is serialized.

Synchronized modifier:
Synchronized modifier can be accessed through threads.

Volatile modifier:
Volatile variable can be changed unexpectedly by other parts of program. These types of variables are used in multi threading programming. 


Constructors in Java:
A constructor is a method that is called implicitly when the object is created. It cannot be called after the object has been created.
In Java, a constructor is written as a public method with no return value which takes
the same name as the class. For example, we can define a class Date as follows:
Class Date {
Private int day ,  month , year;
Public date(int d, int m, int y)
{
Day = d;
Month = m;
Year = y;
}
}
If we write 
Date d = new Date (27,09,2015);
Day = 27, month = 09 , year = 2015
