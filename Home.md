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

<b> problem</b>
If we imagine trying to create classes for each part of an engine we can see that we would soon end up with possibly hundreds of classes with a complicated tree (more accurately it is a graph) structure of dependencies.

![](https://je-ict-live-techblog-assets-eu-west-1.s3.amazonaws.com/wp-content/uploads/2015/10/di_graph.png)



A simplified graph of dependencies for our example. Here the leaf dependencies have to be created first then passed to the objects that depends on them. All objects have to be created in the correct order.

To create our dependencies we would then have to carefully create all our objects in the correct order, starting with the leaf node dependencies and passing those in turn to each of their parent dependencies and so on until we reach the top most or root dependency.

Things are starting to get quite complicated, if we also used factories and builders to create our classes we can soon see that we have to start creating quite a lot of complicated code just to create and pass our dependencies, this type of code is commonly know as boilerplate code and generally it’s something we want to avoid writing and maintaining.

From our example we can see that implementing DI on our own can lead to creating a lot of  boilerplate code and the more complex your dependencies the more boilerplate you will have to write. DI has been around for a while and so has this problem, so to solve it Frameworks for using DI have been create. These frameworks make it simple to configure dependencies and in some cases generate factory and builder classes for creating objects, making it very straightforward to create complex dependencies that are easily managed.

<b>Dagger takes its name from our tree structure of dependencies. Remember more accurately it is a graph of dependencies and in this case the graph is actually a Directed Acyclic Graph or DAG hence the name DAGger.</b>

Dagger took the approach of moving a lot of its workload to compile time rather than runtime and also tried to remove as much reflection from the process as possible, both of which really helped performance when running on mobile applications

<b>reference</b>
https://tech.just-eat.com/2015/10/26/dependency-injection-on-android/

<b>Dagger 1<,b>
Dagger 1 uses compile time to figure out bindings but also uses reflection, and although it is not used to instantiate objects, it is used for graph composition.

All this process happens at runtime, where Dagger tries to figure out how everything fits together, so there is a price to pay: inefficiency sometimes and difficulties when debugging.

<b>Dagger 2</b>
Dagger1 VS Dagger 2

No reflection at all: graph validation, configurations and preconditions at compile time.
Easy debugging and fully traceable: entirely concrete call stack for provision and creation.
More performance: according to google they gained 13% of processor performance.
Code obfuscation: it uses method dispatch, like hand written code.
Of course all this cool features come with a price, which makes it less flexible: for instance, there is no dynamism due to the lack of reflection