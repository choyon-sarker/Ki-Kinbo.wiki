# Documentation Tool: JavaDoc

#### Prepared by

`YUMNA TASNEEM (YT)` 

#### September 2024


## Introduction:

### 1. What is JavaDoc?

JavaDoc tool is a document generator tool in Java programming language for generating standard documentation in HTML format. It generates API documentation. It parses the declarations ad documentation in a set of source file describing classes, methods, constructors, and fields.

**Javadoc - generate HTML pages of API documentation from Java source files**
- [JavaDoc Command](https://docs.oracle.com/en/java/javase/22/docs/specs/man/javadoc.html) 

**Installation Process**
- [Video](https://www.youtube.com/watch?v=CJxMwbJPisw)
- [Blog Page](https://medium.com/@tecnicorabi/mastering-javadocs-a-comprehensive-guide-2bd7b9d6d8dc)

### 2. Basic Syntax:
```java
import java.util.*;
public class SWE {
    public static void main(String[] args)
    {
        System.out.println("Project!");
    }
}
```

### 3. Generation of Javadoc:
To create a JavaDoc you do not need to compile the java file. To create the Java documentation API, you need to write Javadoc followed by file name. 

_`javadoc file_name`_ or _`javadoc package_name`_

### 4. JavaDoc Tags:
Tag | Parameter | Description
-- | -- | --
@author | author_name | Describes an author
@param | parameter description | Provide information about method parameter or the input it takes
@see | reference | Generate a link to other element of the document
@version | version-name | Provide version of the class, interface or enum.
@return | return | Provide the return value

### 5. Example:
```java 
package exa;
import java.util.Scanner;

/**
*
* @author Yash
*/
public class Example {
	/**
* This is a program for adding two numbers in java.
	* @param args
*/
	public static void main(String[] args)
	{
		/**
		* This is the main method 
		* which is very important for 
		* execution for a java program.
		*/

		int x, y;
		Scanner sc = new Scanner(System.in);
		/**
		* Declared two variables x and y. 
		* And taking input from the user 
		* by using Scanner class. 
		*
		*/

		x = sc.nextInt();
		y = sc.nextInt();
		/**
		* Storing the result in variable sum 
		* which is of the integer type.
		*/
		int sum = x + y;

		/**
		* Using standard output stream 
		* for giving the output.
		* @return null
		*/
		System.out.println("Sum is: " + sum);
	}
}
```
Generating document for the above class

_`javadoc exa`_

<img src = "https://github.com/user-attachments/assets/2ecc43bf-e990-4b0c-b3d0-33ec6dc517b7">

### Advantages:
- JavaDoc comments provide a quick way to view method details and return values on hover, saving coding time.
- Frequently used in Oracle's predefined classes (e.g., `ArrayList`, `String`, `Object`).
- Reduces the need to constantly reference the API, though checking the API is still recommended for a full list of methods.
- Helps other developers understand the general purpose of a method without reading the entire code.
- Offers a concise overview of functionality, improving code readability.

### Disadvantages:
- Can clutter the code if not written concisely and clearly.
- Poorly written comments may confuse developers and lead to mistakes.
- Writing and maintaining JavaDoc comments can be time-consuming, especially as the code evolves.





