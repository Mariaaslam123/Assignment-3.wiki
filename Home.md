# Abstract code

package shape;

 abstract class shape {

     abstract void display();

 
}

 class Circle extends shape{

      @Override

       void display(){

              System.out.println("You are using circle class");

       }

}

 class Rectangle extends shape

{

       @Override

       void display()

       {

              System.out.println("You are using rectangle class");

       }

}

class abstractclass{

    public static void main(String args[]) {

          Circle obj = new Circle();

               obj.display();

          Rectangle obj1 = new Rectangle();

                obj1.display();

            }

}
# interface code

package intrface;

 interface I1 {

     void f1();

 }

interface I2{

    void f2();

}

class A implements I1,I2{


    @Override

    public void f1() {

        System.out.println("welcome java");

        
    }


    @Override

    public void f2() {

        System.out.println("using interface");

         }

    public void f3(){

        System.out.println("OOP");

    }

}
  
    class example{

    public static void main(String[] args) {

        A  obj;

        obj = new A();

        obj.f1();

        obj.f2();

        }

        
    }



