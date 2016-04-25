
Q#1:Code.......

public int v=10;

public Javaabstract(int v){

    this.v=v;

      System.out.println(v);

}
public abstract void method(); public void process() { stepbefore(); action(); stepafter();

} public void stepbefore() { System.out.println("stepbefore"); } public abstract void action(); public void stepafter(){ System.out.println("stepafter");

}
}

public class clerk extends Javaabstract implements Employee{

public clerk(int z){
    super(z);
}
@Override
 public void method(){
    System.out.println("my method");
 }
@Override
 public void action(){
      System.out.println("my action");
 }
@Override
public int salary(int n){

    return n;
}
public static void main(String[] args){
    clerk cobj=new clerk(2);
    cobj.stepafter();
    System.out.print(cobj.salary(3));
}
}

public interface Employee {

public int salary(int n);
}






Q#2: variable exist in java interace or not?

Ans: Variables exist in interface Variables declared in interface are public, static and final by default. interface Try { int a=10; public int a=10; public static final int a=10; final int a=10; static int a=0; } All of the above statements are identical. Interface variables must be initialized at the time of declaration otherwise compiler will through an error. interface Try { int x;//Compile-time error }



Q#2&3:Importing methods in the Java library and the use of built in library functions.



The Standard Java library consists of a number of packages Each package consists of a number of classes (that provide similar functionality)

o The classes are organized into packages according to the functionality of the methods in a class. o In other words: A package contains classes with methods that solve a related problem.

• The standard Java library is named java • A package named xxx inside the standard Java library is named java.xxx

Some commonly used packages:

java.lang: Provides classes that are fundamental to the design of the Java programming language.

java.util: Contains the collections framework, legacy collection classes, event model, date and time facilities, internationalization, and miscellaneous utility classes (a string tokenizer, a random-number generator, and a bit array).

Making programs (methods) in Java's standard library more accessible: importing a class:

Rule of usage: o If you want to make a class inside the Java library accessible without using the class path, a Java program must first import the class (with an import clause)

Syntax to import a class from the Java library: import classPathName ;
Examples: import java.lang.Math; public class MyProgram { public static void main(String[] args) { double a;

     a = Math.sqrt(2.0);    // Save computed value in variable

 System.out.println(a); // You can print the saved value later   
  }
}

Q#4:Error in the first Question?



Ans: I think that In the first Question the the error is the in clerk class we don't use the @override. because when i run the code the error occur without the use of @override before describing the Methods.