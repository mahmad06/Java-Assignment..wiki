``      How to create a file in Java?
   
      Java I/O

      createNewFile() will create an empty file.   It creates file if it not exist already and it return false if file exist already.
   
      IOException- if an input/output error occur during the file creation.
      
      Complete program:

     package my;
     import java.io.File;
     import java.io.IOException;
     public class CreateFile
{
     public static void main (String abc[])

{

     File file = new File("C:\\ahmad.txt");
 
    boolean fvar = file.createNewFile();

     if (fvar)

{

    System.out.println("File created Successfully");

}

else 

{

  System.out.println("File Already Exists");

}

}

}