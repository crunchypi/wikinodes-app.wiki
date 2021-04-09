## 1: Why?

There are a few callbacks from child2child (React component hierarchy) and this was an attempt at trying to use an observer pattern for a relatively clean implementation.

Some additional usage details: 
```
// # This class is a bare implementation of what can be thought
// # of as an observer pattern but with the difference that this
// # class stores multiple different observers and can be used
// # by multiple different subjects at the same time. This is
// # because of a inner registry that tracks references and
// # identifier strings. It may be a bit of a mess but is better
// # than- and an alternative to passing callbacks up, down and
// # between react components (between component children).
// #
// # The setup and usage is very simple and here is a brief
// # usage pointer (more details are in the very short cls):
// #    You have two components, the former (A) wants to
// #    notify the latter (B) with a callback when some
// #    new state/event happens.
// # 
// #    Give a shared instance of this class to both components
// #    and register B as an observer by calling 'registerObserver'.
// #    The arguments here (read the doc above the method) should
// #    provide enough information to keep everything unique, even
// #    if B is one of many instances of some class, and all instances
// #    are registered. 
// # 
// #    Then, when an even occurs and A want's to notify, call
// #    'callbackFuncs', which gives an array of functions, and
// #    use them. The function signature of these callbacks hasn't
// #    gotten much consideration in this implementation, since the
// #    class below was written to solve a specific purpose (pass
// #    just a string in a couple of callbacks).

```

----
## 3: Index.
Note, all of these are methods if class **CallbackManager** (constructor ignored):
- [```registerObserver(subjectClassName, subjectFuncName, observerRef, observerFuncName, callback)```](#registerobserversubjectclassname-subjectfuncname-observerref-observerfuncname-callback)
- [```callbackFuncs(subjectClassName, subjectFuncName)```](#callbackfuncssubjectclassname-subjectfuncname)

----
## 4: Details.

#### registerObserver(subjectClassName, subjectFuncName, observerRef, observerFuncName, callback)
Here, an observer instance can register a callback for a subject. The callback is called when a subject decides. The arguments are as follows:
```
    // #    subjectClassName    : proper class name of target subject.
    // #    subjectFuncName     : proper func name of target subject cls.
    // #    observerRef         : reference from observer (use 'this' here).
    // #    observerFuncName    : the func name in which this func is called.
    // #    callback            : callback
```
<br>

#### callbackFuncs(subjectClassName, subjectFuncName)
Get all observer callback funcs for a specific subject. Use case: when a subject wants to notify observers.
<br><br>
