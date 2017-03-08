The component deals with  creation, configuration and retrieve of consumers.
Also has **command**, **configuration** and **getter** methods of the whole tree system.

## **Methods**

### Getter
* newLime(Optional<String> key) get a new instance of Lime(consumer) builder
* getWireSize()                 get a map key=> size of items in each consumers 
* getWireBy(String key)         get the queue related to the lime key
### Command
* shutdownLimeBy(String key)
* submitUncommited()
* clearCutBrutal()
* clearCutAwaitActs(millis)

### Configuration
* setTimeoutForInactivity(millis)
* addListener(TreeLifeCycleListener)
