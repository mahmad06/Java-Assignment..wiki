
***
      
Q.1.     **Object in Java**:
      ** An Objects are entities in your program that you manipulate by calling methods. Collection of fields ( object state,data members,instance variable).**     
         Each object has its own memory for maintaining state (fields).
         All objects of the same type share same code.
         for Example,  Suppose water heater as an object that can carry out the "get hot water" method.
                       When you call that method to enjoy a hot shower, you  don't care whether the water 
                       uses gas heater or solar power.


Q.2.       **What is Class:**
              A class describes a set of objects with the same behavior.
              For Example, In Java Program : System.out object belongs to the print stream class. Or " Hello World"
              objects belong to the string class.
      
Q.3.      **Difference between Object and Class:**

             **Object:**	                                                 **Class:**
Is an instance of a class . 	                        Is template for which objects are created.
Is a real world entity as like Pen, mobile, chair.	Is a logical entity.
Object is created through new keyword.
e.g     Student s1 = new student();	                Is declared using class keyword.
e.g       class Student {}
Allocates memory when it is created.	                Does not allocated memory when it is created.
Many ways to create object.
New keyword,  new Instance () method.                	Only one way to define class in Java using class keyword.
	
	
 Q.4.  **Data Types in Java:**
             
           Primitive Data Types:  
       A "data type" is a classification of data, which can store a specific type of information. Data types are primarily used in computer programming, in which variables are created to store data. 
      
       The term "data type" and "primitive data type" are often used interchangeably. Primitive data types are predefined types of data, which are supported by the programming language. i.e int,float etc.

       Java has Eight Primitive data types, including four integer, two floating point values.
       Each of the number type has a different range.

      Primitive Data types:
 
       Type:                                  Description:                           Size in memory:     Syntax:  
                    
       int                               minimum value:–2,147,483,648                  4 Bytes.      int a = 1000;
                                         maximum value: 2,147,483,647  
      
       byte                              minimum value: -128                           1 Byte.       byte b= -7;
                                         Maximum value:  127
      
       short                             minimum value: -32,768                        2 Byte.     short s = 1000;         
                                         Maximum value:  32767  
      
       long                              minimum value: –9,223,372,036,854,775,808     8 Byte.        long b =765;                       
                                         Maximum value:  9,223,372,036,854,775,807

       double                            minimum value:                                8 Byte.      double d=12.5;           
                                         Maximum value:

     
      float                               minimum value:                               4 Byte.     float f = 90.8;                                                      
                                          Maximum value:
    
      
      char                                minimum value:   0                           2 Byte.     char a = 'M' ;                     
                                          Maximum value:   65535


         Non Primitive Data Types:
  
         Non-primitive data types are not defined by the programming language, but are instead created by the programmer itself. They are sometimes called "reference variables," or "object references," since they reference a memory location, which store the data. In "Java programming language", non-primitive data types are simply called "objects" because they are created, rather than predefined data types. While an object may contain any type of data, the information referenced by the object may still be stored as a primitive data type. 
