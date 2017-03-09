Lime is a runnuble that contains the generic logic to get an item from a BlockingQueue<T>  and consume it through an Act<T> function.
Merging Lime and Act and Submitting it into  Tree, gives us  some advantages:

* Runnuble Auto recommit in case of error, with not consumed items preservation.
* Forced stop in case of item flow slower than certain amount of time defined in millis
* Connection to others runnuble's queue