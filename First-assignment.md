**Q NO 1 : What is class in java?**

      ** Class**:

      A class can be defined as a template/blue print that describes the behaviors/states that object of its type support.
      Syntax: 

     class MyClass {
     field, constructor, and 
     method declarations
     }

** QNO2:Difference  between Local & Class level veriables?**

    ** Local variables: **

        Variables defined inside methods, constructors or blocks are called local variables. The variable will be declared and initialized within the method and the variable will be destroyed when the method has completed.
public class ClassVar {
  private static int classVariable;

  public static void main(String args[]) {
    classVariable = 101;
    System.out.print(classVariable);
  }
}

** Class variables: 

      Class variables are variables declared with in a class, outside any method, with the static keyword.
Syntax:
class Taxes{
static int count;
}
 **QNO3: What is constructor? **

** Constructor:**

       Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.

Types of java constructors
There are two types of constructors:
 
** Default  constructor**

       A Constructors that have no any  parameters is known as default constructor.
Example of parameterized constructor

Student4(){  

    }  
** Java parameterized constructor**

        A constructor that have parameters is known as parameterized constructor.
Example of parameterized constructor
	Student4(int i,String n){  
	    i = 10;  
	  n  =  name ;  
	    } 
 
	**QNO4:What is getter & setter?**

	 **Getter:**

        It is used to  get value of a  private variable .
	Syntax:
	Public int getA(){
	Return this.a;
	}

	## Setter:

        It is used to set a value of a private variable. 
	Syntax:
	Public void seta(){
	This.a=a;
	}


** QNO5: What are access modifiers in java?**

There are two types of modifiers in java :
** 1: public access modifier**

         Fields, methods and constructors declared public  within a public class are visible to any class in the Java program, whether these classes are in the same package or in another package.
**2 : private access modifier**

         The private fields or methods cannot be used for classes and Interfaces. It also cannot be used for fields and methods within an interface. Fields, methods or constructors declared private are strictly controlled, which means they cannot be accesses by anywhere outside the enclosing class. A standard design strategy is to make all fields private and provide public getter methods for them.

