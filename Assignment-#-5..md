   Mutable and Immutable objects in Java:

   Mutable objects Mutable classes like StringBuffer or your own custom class where it doesn't have above all qualities. when your object state is changed your hashcode is changed. This means any thread can change your object state and thus resulting in inconsistency.


An object is considered as Immutable if its state cannot change after its constructed. Immutable objects are particularly useful in concurrent applications. They cannot change their state.

     Rules to define immutable objects:

     Make all fields final and private.

     Don't allow subclasses to override methods. Easy way to create immutable object is declare the class as final.

    Don't provide method that modifies the mutable object.
   
       * Example of Immutable object:

      class Program {

     public static void main(String[] args) {
   
     String str = "HELLO";
   
     System.out.println(str);
    
     str.toLower();
    
    System.out.println(str);
   
   }

   }