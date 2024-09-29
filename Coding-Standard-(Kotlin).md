# Coding Standard of Kotlin
# Author 
`CHOYON SARKER (CS)`
#### September 2024

## 1. Naming Convention

#### 1.1.1 General
Use descriptive but concise names that reflect the purpose of variables or functions. Avoid names that are overly generic or too detailed.
- **Bad practice:**
   - data_structure
   - my_list
   - info_map,
- **Good practice:**
   - userProfile – Describes a profile object related to the user.
   - menuOptions – Defines options within a menu.
<img src='https://github.com/user-attachments/assets/30d5271b-64e7-46fa-9de0-071892456af2'>

#### 1.1.2 CamelCase for Abbreviations:
When using CamelCase, capitalize all letters of abbreviations or acronyms
(e.g., HTTP, URL, XML, JSON). This makes the names clearer and more in line
with widely adopted practices.
- Bad Practice:
   - HttpServer
   - xmlParser
   - jsonResponse
- Good Practice:
   - HTTPServer
   - XMLParser
   - JSONResponse
<img src='https://github.com/user-attachments/assets/f9717af4-1ecc-4d39-904f-0a30645e5fb1'>


### 1.2 Packages

- Package names are written in **lowercase** and typically follow the reverse
    domain name convention, just like in Java.
- Avoid using underscores or capital letters in package names.

<img src='https://github.com/user-attachments/assets/e6edbee3-bac0-453b-8ea5-0dc84b651914'>


### 1.3 Classes and Interfaces

- **PascalCase** (UpperCamelCase) is used for class and interface names.
- Class names should be **nouns**, while interface names can be adjectives
    or nouns depending on the usage.
<img src='https://github.com/user-attachments/assets/19c30d15-5387-4ce2-9f10-924dcf269ae7'>


## 2. Functions and Methods

- Use **camelCase** for function names.
- Function names should describe actions, and typically be **verbs**.

<img src='https://github.com/user-attachments/assets/e9e4cd9a-29c9-4955-aa8d-ca5aebb6e940'>


## 3. Variables and Properties
### 3.1 Variables
- Variable and property names should also use **camelCase**.
- Use short but meaningful names that describe the purpose of the
    variable.
Boolean properties should follow naming conventions such as:
- **isX, hasX, canX, shouldX**

<img src='https://github.com/user-attachments/assets/667f50c6-73dd-40ce-9de2-c3acf4f13f0e'>
<img src='https://github.com/user-attachments/assets/8d87dc7d-7578-4950-a984-1cbbb21bee92'>

### 3.2. Constants (Immutable Variables)

Use **UPPER_SNAKE_CASE** for constants, declared with **const val**

<img src='https://github.com/user-attachments/assets/dafd4de4-3924-4cf1-bcd7-1f6e000f8d01'>

## 4. Enums

Enum names should follow **PascalCase** , and enum constants should be written
in **UPPER_SNAKE_CASE**.
<img src='https://github.com/user-attachments/assets/a8d8b864-a9a0-482d-aa3e-24e555d8a290'>


## 5. Type Parameters (Generics)
Use single, uppercase letters such as T, E, K, V, or descriptive names starting
with T.
<img src='https://github.com/user-attachments/assets/b35a4486-a8f0-4905-bc27-aa68873cdc83'>
<img src='https://github.com/user-attachments/assets/552af8cb-00e0-4199-9637-4473ac8a91c3'>

## 6. Test Method Names
- Kotlin allows more descriptive function names, and when writing test
    methods, use **camelCase** with descriptive names.
- It's common to prefix test functions with should or test.
<img src='https://github.com/user-attachments/assets/b907312d-723b-40ea-a349-f7753f3de323'>


## 7. Companion Object and Factory Names

- Companion object names should be **PascalCase** if given a name. If
    unnamed, refer to the default name companion.
- Factory methods should follow function naming conventions.
<img src='https://github.com/user-attachments/assets/88876f67-3495-4e72-83e4-25d11daad19e'>

## 8. Extension Functions

- Use **camelCase** and keep the function names consistent with regular
    function naming conventions.
- The function name should describe what it extends and what it does.
<img src='https://github.com/user-attachments/assets/883b9818-1605-4bf7-a0c9-cf865471ebc0'>

## 9. Annotations

- Annotations are usually **PascalCase** , similar to class and interface
    naming.
<img src='https://github.com/user-attachments/assets/b02a1021-f9ea-49df-a511-df36262c7f45'>


## 10. Coroutines (Suspending Functions)

- Suspending functions in Kotlin typically include the suspend keyword.
    The name can reflect an asynchronous action but follows the same
    naming conventions as functions.

<img src='https://github.com/user-attachments/assets/b2835d92-8f5f-4d85-bc7d-727450d10db7'>

## 11. White Spaces

### 11.1 indentation

- Use **4 spaces** for indentation, and do not use tabs. This makes the code
    and comments uniform across different text editors.
<img src='https://github.com/user-attachments/assets/e76283a3-93f1-48c4-b7f1-1ca019137a05'>

### 11.2 Spaces After KDoc Tags

- After the @param, @return, and other KDoc tags, there should
    be **exactly one space** before the description starts.
<img src='https://github.com/user-attachments/assets/cf7a4d86-c8c6-40bc-9ab1-b8d9a3fc8940'>

### 11.3 Blank Lines Between Sections

- Use **one blank line** to separate different sections of the KDoc, like the
    description and tag sections (@param, @return, etc.), for clarity.
<img src='https://github.com/user-attachments/assets/237baf29-55f7-4cf3-9156-aea56c4d18c2'>

### 11.4 Spaces Around Operators and Keywords
- Always use spaces around operators like =, +, - , *, and between control
    keywords and their parentheses, such as if (condition) and for (item in
    list).
<img src='https://github.com/user-attachments/assets/942a4bc2-bdbd-41b0-9153-be8d18a5add4'>

### 11.5 No Trailing White Spaces
- Avoid trailing white spaces at the end of lines. Many editors can
    highlight or automatically remove them.



### 11.6 Spaces Before and After Curly Braces

- Ensure **one space** before { in control structures and after } in the closing
    block.
<img src='https://github.com/user-attachments/assets/fbcd5e72-54bd-4507-aa67-32419c2c85d2'>

### 11.7 Blank Lines Between Methods

- Place a **blank line** between methods and class members to increase
    readability.
<img src='https://github.com/user-attachments/assets/979ec705-6c28-4f9e-9e78-d95abbeb32ca'>

### 11.8 Alignment of Parameters in Method Signatures
- When method signatures are long and span multiple lines, align
    subsequent lines properly by starting them with **four spaces** after the
    opening parenthesis.
<img src='https://github.com/user-attachments/assets/f7def9ca-481f-41b6-85d9-c4e61f3db781'>

## 12. Curly Braces

- Open curly braces { should not be followed by a new line. They should be
    at the end of the line.
- Closing curly braces } should be on a new line aligned with the beginning
    of the corresponding block.
<img src='https://github.com/user-attachments/assets/e118a35a-725d-4b61-9f46-dd2af2981a7e'>

## 13. Commenting
### 13.1 KDoc Commenting

- Use KDoc (/** */) for documenting functions, classes, and parameters.
- Always document public APIs and provide a description of parameters
    and return types.
<img src='https://github.com/user-attachments/assets/c9777c48-4388-4b26-8f9f-77cad1ce5d3c'>

### 13.2 Single line and Multi line comments

- Comment every **3 - 7 lines of code**.
- Use single-line comments (//) for short explanations.
- Use multi-line comments (/* */) for detailed documentation or block
    comments.
<img src='https://github.com/user-attachments/assets/50dbfb6e-0f2f-427b-b929-adbc675c5d87'>

## 14. Exception Handling
- Always handle exceptions using **try-catch** blocks.
- Provide meaningful messages for exceptions.

<img src='https://github.com/user-attachments/assets/e3176493-c80a-4874-ab49-8629fe11a27e'>


## 15. Import Formatting
- **Group imports logically** by keeping similar types of imports together
    (standard library imports, third-party imports, project-specific imports).
- **Avoid wildcard imports** (e.g., import kotlin.*). Instead, import only what
    is necessary.
- **Static imports** should follow regular imports, ensuring that they are
    placed after the non-static imports.

<img src='https://github.com/user-attachments/assets/b3868f9b-ac29-432f-bd4c-ffe4a98aaf66'>


## 16. File and Folder Structure

- Organize files logically by **feature or module** , grouping related
    components (e.g., models, services, views) in the same folder.
- Use consistent folder naming and structure to make the project easy to
    navigate. Folder names should follow **lowercase naming**
    **conventions** with no underscores.
<img src='https://github.com/user-attachments/assets/b7a6907b-d7dd-43a8-9415-c64dd3ba6bdb'>

## 17. Code Reusability

- Break down large tasks into **smaller, reusable functions**. This increases
    readability, maintainability, and testability of the code.
- Avoid code duplication by creating methods that handle repetitive logic
    and can be reused in multiple parts of the application
**Example** : Instead of repeating the same logic in multiple places, extract it into
a reusable function:
<img src='https://github.com/user-attachments/assets/cdb465d9-0ab8-4082-b8e6-7b600c211b91'>

## Summery Table

<b id="docs-internal-guid-17271159-7fff-56c2-784e-c3f1f106518c" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">
Component | Naming Convention | Example
-- | -- | --
Class/Interface | PascalCase | `Person`, `Drivable`
Function | camelCase | `calculateTotal()`, `printReport()`
Variable/Property | camelCase | `firstName`, `totalAmount`
Boolean Property | isX/hasX/canX | `isActive`, `hasPermission`
Constant | UPPER_SNAKE_CASE | `MAX_RETRIES`, `API_ENDPOINT`
Package | lowercase | `com.example.myapp`
Enum | PascalCase, UPPER_SNAKE_CASE | `Color`, `RED, GREEN, BLUE`
Type Parameter (Generic) | Single Letter (T, E, K) | `Box<T>`,`Mapper<InputType, OutputType>`
Test Methods | camelCase | `shouldReturnCorrectTotalWhenItemsAdded()`
Extension Functions | camelCase | `String.isValidEmail()`
Companion Object | PascalCase | `companion object Factory`


## References
1. [Official Kotlin Documentation (KDoc):](https://kotlinlang.org/docs/kotlin-doc.html)
2. [Documentation with KDoc for Kotlin/Android](https://medium.com/@drflakelorenzgerman/documentation-with-kdoc-for-kotlin-android-a93c99dfe74)
3. [Kotlin Style Guide by Android Developers:](https://developer.android.com/kotlin/style-guide)
4. [Kotlin Style Guide on github](https://github.com/ditn/KotlinStyleGuide)
