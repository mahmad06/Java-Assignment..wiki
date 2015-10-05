   Abstraction in Java:

       Abstraction is a process of hiding the implementation details and showing only functionality to the User.  

   Abstract in Java:
       
       A class for which you cannot create objects is called an abstract class.  In Java, you must declare all abstract classes with the reserved word "abstract".
   
       It needs to be extended and its method implementation.
    
       It cannot be instantiated.
   
       General Syntax.

       abstract type name (parameter-list);

       Example of abstract class that abstract method:

       abstract class bike  {

       abstract void run();

      }

      class honda extends bike {
     
      void run()
      System.out.println("Running Safely");
                               }
        
     public static void main( String abc[])

{
  
    bike obj = new honda();

    obj.run();

}

}

       Interface in Java:

     An interface in Java is a blueprint of a class. It has static constant and abstract methods only.
     A Java interface type declares methods but does not provide their implementations.
     The interface in Java is a mechanism to achieve fully abstraction. 

     Declaring Interfaces:
 
     interface keyword is used to declare an interface. Example of interface:
  
     interface print  {

     void print();
 
     }

     class i1 implements print{
 
     public void print()
    
     System.out.println("Hello World");

    }

    public static void main( String abc[])

    {

    i1 obj = new i1();

    object.print();

    }

    }
          


 
      