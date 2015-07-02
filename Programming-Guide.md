# What is Stone?
Stone is a library built on Java 8 and functional concepts that simplifies the process of storing and retrieving simple text based data intended to store program settings. Stone allows you to create data templates, storing default and current values. These templates can be altered during runtime, saved to the system, and loaded back in at the start of your program. The idea this library implements is common in desktop applications, and implementing it over and over again using the Java standard library XML tools can be a pain. Code using the standard library is typically hundreds of lines longer than its Stone equivalent, making Stone a perfect tool for rapid development and easy prototyping.

# Guide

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

---

### Property Pool and Template Basics

After this we will create a template using this data and the Property Pool class. The Property Pool class is used in a very specific way. Its methods are called in a certain order and the class forms your data structure from those instructions. To create a simple Property Pool with a single group, and a single property you would do the following.

```java
PropertyPool p = new PropertyPool();

p
    .group("groupName")
        .property("propertyName", "defaultValue", "currentValue")
    .end();
```

---

### Property Pool and Template Details

Each action method returns a Property Pool object so that methods can be chained. The end() method ends the most recent group's scope. Anything between the initial group and its matching end is in that group. Formatting the code in the style above, similar to how HTM tags are formatted, helps the programmer better understand the structure.

Groups can have both properties and groups as their children because both Property and Property Group are children of the Property Element class.

```java

p
    .group("groupName0")
        .group("childGroup")
            // This property is a child of groupName0 and childGroup
            .property("propertyName0", "defaultValue", "currentValue")
        .end()
        // This property is only a child of groupName0
        .property("propertyName1", "defaultValue", "currentValue")
    .end()
    .group("groupName1")
        // Passing only two arguments sets the second as both
        // the current and default value.
        .property("propertyName2", "defaultAndCurrentValue")
    .end()
```

---

### Property Names, Values, and Types
Each Property Element, which includes normal Properties and Property Groups, has both a name and a type. Properties differ from Property Groups in that only Properties are able to have a value, and only Property Groups are allowed to have children.

##### Name
The name is inteded to be a specific and indetifying ID. Though possible, it not recommended that these be repeating. An example of names would be "userFirstName" or "gameSavePath".

The name is typically passed in as the first argument to a Property Element.

```java
p
    .group("groupName")
        .property("propertyName", "propertyValue")
    .end()
```

 _Some features of the program, like traversing the entire Property Pool to find an element of a certain name, may assume multiples may not exist and simply return the first one. Methods are provided to accomodate for repeating names._

##### Value
A value is what your setting is storing. For example, the value of a Property with the name "userFirstName" may be "Michael". Only Properties have values; Property Groups do not.

##### Types
Types are similar to names, but are repeating. They are used to group together Property Element of the same type. For example, the types of two Properties named "userFirstName" and "userLastName" may both have type "userInfo".

To apply a type, simply call the type method. It will add a type to the last thing that was created. Formatting type calls such that they are on the same line, behind a Property or Property Group creation call makes for the best reading experience.

```java
p
    .group("userGroup")
        .property("firstName", "Michael").type("userInfo")
    .end()
```

Applying a type to a group is also possible and is just as easy.

```java
p
    .group("groupName").type("userGroup")
        // etc...
    .end().
```

---

### Viewing the Property Pool Structure

The property pool includes multiple methods that help visualize the data you have created. 

##### p.show()
Shows the stacked data that represents the current state of the Property Pool. This format is easily readable and represents what you will be dealing with when traversing, filtering, and searching for properties in the Property Pool.

##### p.showXML()
Fully converts the Propery Pool to an XML document and then displays the formatted output of that conversion. Using this for debugging should only be considered in dire situations since it is harder to read and less closer the the theoretical data than using `p.show()` would be.
