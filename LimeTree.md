The component deals with  creation, configuration and retrieve of consumers.
Also has **command**, **configuration** and **getter** methods of the whole tree system.

## **Methods**

### Getter
* newLime(Optional<String> key)    _Get a new instance of Lime(consumer) builder_
* getWireSize()                    _Get a map key=> size of unconsumed items in each consumers_
* getWireBy(String key)            _Get the queue related to lime key_

### Command
* shutdownLimeBy(String key)      _Shutdown a consumer by its key_
* submitUncommited()
* clearCutBrutal()
* clearCutAwaitActs(millis)

### Configuration
* setTimeoutForInactivity(millis)
* addListener(TreeLifeCycleListener)
