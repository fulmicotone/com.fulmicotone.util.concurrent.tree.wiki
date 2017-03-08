The component deals with  creation, configuration and retrieve of consumers.
Also has **command**, **configuration** and **getter** methods of the whole tree system.

## **Methods**

### Getter
* newLime(Optional<String> key)
* getWireSize()
* getWireBy(String key)

### Command
* shutdownLimeBy(String key)
* submitUncommited()
* clearCutBrutal()
* clearCutAwaitActs(millis)

### Configuration
* setTimeoutForInactivity(millis)
* addListener(TreeLifeCycleListener)
