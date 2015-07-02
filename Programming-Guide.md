# What is Stone?
Stone is a library built on Java 8 and functional concepts that simplifies the process of storing and retrieving simple text based data intended to store program settings. Stone allows you to create data templates, storing default and current values. These templates can be altered during runtime, saved to the system, and loaded back in at the start of your program. The idea this library implements is common in desktop applications, and implementing it over and over again using the Java standard library XML tools can be a pain. Code using the standard library is typically hundreds of lines longer than its Stone equivalent, making Stone a perfect tool for rapid development and easy prototyping.

### Files and Setup
In this example, we will say our program is a simple game client. We want to store the user's information like their username and age, a few UI related settings, and the path that they specified for their saved game files.

To start off, we will check whether or not the desired Stone file exists. Depending on the structure and location of the rest of the stored data of your application, this step could differ depending on your needs. In this case, if the file does not exist, it indicates that this person may be a first time user, if the file does exist, we can read in its data.

```java
File file = new File("/path/to/settings.xml");

if (file.exists() == false)
{
    //...
}
```

If the file test indicates its their first time using the program, in this case you'd want to gather needed information through some kind of setup wizard. _Which will most likely be a bit more complicated than the following!_

```java
Scanner scanner = new Scanner(System.in);
			
System.out.print("First Name: ");
String firstName = scanner.nextLine();
			
//etc...

scanner.close();
```

### Property Pool and Templates

After this we will create a template using this data and the Property Pool class. The Property Pool class is used in a very specific way. Its methods are called in a certain order and the class forms your data structure from those instructions. To create a simple Property Pool with a single group, and a single property you would do the following.

```java
PropertyPool p = new PropertyPool();

p
    .group("groupName")
        .property("propertyName", "defaultValue", "currentValue")
    .end();
```

Each action method returns a Property Pool object so that methods can be chained in this manner.