TreeLime is a java component that try to simplifies a producer / consumer pattern.
We imagined the component as a fruit tree where each consumer (lime) listening on its queue (root/wire) and is interconnected with others.
(I think this Isn't just the weed, but for give to  memory simple images references.)

## The Main concepts:
* **Tree** Creates, Configures and Retrieves Consumers.
* **Lime** is a consumer, it manage the cycle of item retrieving and  elaborates it through his act function.
* **Act**  is the consumer function

## What it does:
* stop whole tree and consumers after inactivity expressed in millis
* stop consumer after inactivity expressed in millis
* follow the tree life cycle through a custom interface
* wait until all consumer have finished 
* resubmit a consumer if terminated unexpected
* intercept each item submit through a monitor runnuble

Follows an accurate graphical representation

![](http://i65.tinypic.com/2rf90s9.jpg) 
* **A** Fruits Consumers area
* **B** Trunk  Commons Area here can intercept any item added
* **C** Roots  Each root is related to a fruit. It's a tool to submit an item inside a fruit.  

 

