The component deals with  creation, configuration and retrieve of consumers.
Also has **command**, **configuration** and **getter** methods of the whole tree system.
Following a short description of the main methods:

## **Methods**

### Getter
* newLime(Optional<String> key)    _Get a new instance of Lime(consumer) builder_
* getWireSize()                    _Get a map key=> size of unconsumed items in each consumers_
* getWireBy(String key)            _Get the queue related to lime key_

### Command
* shutdownLimeBy(String key)      _Shutdown a consumer by its key_
* submitUncommited()              _Submit the consumer created but not committed in the threadpool_
* clearCutBrutal()                _Shutdown the whole tree and consumers immediately_
* clearCutAwaitActs(Optional<Long> millis) _Waits until all  consumers finish_

### Configuration
* setTimeoutForInactivity(millis)     _Set time in millis of inactivity allowed. After will be invoked clearCutBrutal_
* addListener(TreeLifeCycleListener)  _Adds a listener to follow the entire tree life cycle_
