## Import the Mod

Add my maven repo:
```groovy
maven {
    name = "TheClashFruit's Snapshots"
    url  = "https://mvn.theclashfruit.me/snapshots"
}
```

Add Wasmer as a mod implementation:
```groovy
modImplementation("me.theclashfruit:wasmer:0.1.0-alpha+mc1.20.4+chicory0.0.9")
```

## Using the API

### Create a Custom Method

```java
public class MyAwesomeMethod extends WasmMethod {
    public MyAwesomeMethod() {
        this.fieldName = "my_awesome_method";

        this.params  = List.of(...);
        this.returns = List.of(...);
    }

    @Override
    public Value[] execute(Instance inst, Value... args) {
        // ...
    }
}
```

### Register a Custom Method

Register your methods in `preLaunch`.

```java
MethodRegistry.register(new MyAwesomeMethod());
```