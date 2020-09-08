### Setup
To modify a file, you need a FileManager for your File, make one using this snippet
```java
FileManager fm = new FileManager(new File("hello_world.txt"));
```

### Usage
To create the file use 
```java
fm.create();
```

To write text into the file use 
```java
fm.write("Hello World!");
```

To read the content of the file use 
```java
String x = fm.read();
```