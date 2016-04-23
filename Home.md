# package abstract1;


public abstract class A {

    public void Bike()

    {

        System.out.println("bike is created");
       
    }
     abstract void run();
    void changeColor()
    {
        System.out.println("color is changed");
    }
}

package abstract1;


public class B extends A

{

 public void run()

 {

     System.out.println("safly running");

 }

}


package abstract1;


public class Abstract1 {

   
    public static void main(String[] args) 

    {

       A obj = new B();

       obj.run();

       obj.changeColor();

    }

    
}


# interface


public interface Structure

{

    public int Sum(int a, int b);

    public int Sub(int a, int b);

    public int Mul(int a, int b);

    
}

public class ABC {

    public int Sum(int a, int b)

    {

        int c = a+b;

        System.out.println("sum is" +c);

        return 0;

    }

    public int Sub(int a, int b)

    {

        int c = a-b;

        System.out.println("subtraction is" +c);

        return 0;

    }

    public int Mul(int a, int b)

    {

        int c = a*b;

        System.out.println("Multiplication is" +c);

        return 0;

    }

    public static void main(String[] a)

    {

      ABC obj = new ABC ();

      obj.Sum(10, 30);

      obj.Sub(30, 10);

      obj.Mul(5, 20);

    }

    
}


