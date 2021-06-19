## Binding  
     Calling any method in a class by the main method using classname.methodname() is called binding.
_____________________________________________________________________________________________________________

     Dynamic Binding Example is given below :
    public class Animal {
   
    void eat(){
    System.out.println("This is Animal");
       }
      }

    public class Dog extends Animal {
    
      void eat(){
       System.out.println("This is dog");
       System.out.println("Dog is eating");
     }  
 
    public static void main(String args[]){
    Animal ani = new Dog();    // Dynamic Binding
     ani.eat();      // eat() method of Dog class will be invoked
     }
    }  