     Garbage Collector: 

         In Java, garbage means referenced objects.
     Garbage collection is process of reclaiming the run-time unused memory automatically. In other words it is the way to destroy the unused objects. Java provides this facility and make the memory free automatically. In short, Java provides better memory management.
 
    
      Advantages of Garbage Collector:

     * It makes Java program efficient because it utilize memory very efficiently.
     * It is automatically done by J.V.M , So we have not to make extra effort.

      **How can an object be referenced? **
  
     1. By nulling the reference.
     2. By assigning a reference to another.
     3. By anonymous object etc.
 
          For Example:
      "By Nulling the reference"

      Employee e = new Employee();
      e = null;

      "By passing a reference to another"

        Employee e1 = new Employee();
        Employee e2 = new Employee();
        e1 = e2 ; 
      // here e1 is as a garbage collector.

       "By anonymous object"

       new employee();