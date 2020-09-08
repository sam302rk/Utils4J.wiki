### Setup
To setup the logger, you need a Class implementing LogStyle.

Add to your main class following code:
```java
Logger logger = new Logger("Main", new MyLogStyle());
```

And MyLogStyle looks like this
```java
public void printMessage(String prefix, String message, LogLevel level) {
        System.out.println(prefix + " >> " + message);
}
```

### Usage
To use the logger, use this code snippet
```java
logger.log("Hello World");
```
This will use LogLevel.INFO by default, to change this use this snippet

```java
logger.log("Hello World", LogLevel.INFO);
```
You may change the LogLevel to
- INFO
- WARNING
- ERROR and
- CRASH