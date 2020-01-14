<b>Dependency Injection</b>
When we write code we will often find that our classes will have dependencies on other classes. 
So class A might need to have a reference, or dependency to class B. To make things a little clearer 
let’s look at the case where we have a Car class that needs to use an Engine class.

public class Car {  

    private Engine engine;

    public Car() {
        engine = new PetrolEngine();
    }
}


This code works fine, but the downside is that the coupling between the Car and the Engine is high. 
The Car class creates the new Engine object itself and so it has to know exactly what Engine it needs, 
in this case a PetrolEngine. Maybe we could do a little better and reduce the coupling, 
so let’s look at a different way of creating this Car class.

public class Car {   

    private Engine engine;

    public Car(Engine engine) {
        this.engine = engine;
    }
}

Here we have passed the Engine into the Car via the car’s constructor method. 
This means that the coupling between the two objects is now lower. 
The car doesn’t need to know what concrete class the Engine is, it could be any type of Engine 
as long as it extends the original Engine class. 
In this example since we have passed, or injected, the dependency via the Car classes constructor 
we have performed a type of injection known as <b>constructor injection, </b>
we can also perform injection via methods and with the use of DI frameworks directly into fields. 
So that’s really all there is to DI. 
<b>At its most basic it is just passing dependencies into a class rather than instantiating them directly in the class.</b>