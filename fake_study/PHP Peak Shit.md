
## PHP Hypertext Preprocessor

#### What can PHP do?
- Genrate dynamic webpage content
- can create, open, read, write, delete and close files on the server
- can collect form data
- can send & receive cookies
- can add, delete, modify data in your database
- can be used to control user-access
- can encrypt data

#### Why PHP?
- run on all platforms
- is compatible with almost-all servers used today
- support a wide range of database
- free and open source
- easy to learn and runs efficiently on the server side

### History of PHP
| **Version** | **Year** | **Key Features**                                                                                                                                                                             |
| ----------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PHP 1**   | 1994     | - Created by Rasmus Lerdorf  <br>- Initially for HTTP logging and server-side form handling on UNIX                                                                                          |
| **PHP 2**   | 1995     | - Server-side embedded scripting language  <br>- Added database support, file uploads, variables, arrays  <br>- Introduced recursive functions, conditionals, loops, and regular expressions |
| **PHP 3**   | 1998     | - New parser by Zeev Suraski and Andi Gutmans  <br>- Support for ODBC data sources and email protocols  <br>- Cross-platform compatibility                                                   |
| **PHP 4**   | 2000     | - Introduced Zend Engine  <br>- Improved performance as a standalone web server component  <br>- Enhanced security features                                                                  |
| **PHP 5**   | 2004     | - Zend Engine II  <br>- Robust object-oriented programming (OOP)  <br>- Improved XML support with **libxml2**  <br>- **SQLite** bundled                                                      |
| **PHP 7**   | 2015     | - Skipped PHP 6  <br>- Major performance improvements (up to 2x faster than PHP 5)  <br>- Reduced memory usage  <br>- Added scalar type and return type declarations                         |
| **PHP 8**   | 2020     | - Introduced Just-In-Time (JIT) compiler  <br>- Added union types  <br>- Improved error handling and new language constructs (e.g., `match` expressions)                                     |

### Features of PHP
- Simple, familiar ease of use
- Flexibility
- Open-source
- Cross-platform compatibility
- Fast and efficient performance

#### Merits
- Is a Sever Side Scripting Language that is embedded in HTML
- Used manage dynamic content, databases, session, tracking, even build entire E-commerce sites.
- Integrated with popular DB like MYSQL, PostgreSQL, Oracle, Sybase, Informi and MS SQL Server
- Is fast in its execution, especially when compiled as an *Apache* module on the UNIX side. The MYSQL server, once started, executes even every complex queries with huge result sets in record-setting time.
- Supports major protocols POP3, IMAP and LDAP
- PHP4 added support for JAVA and distributed object architectures (COM and COBRA), making n-tier development a possibility for the first time.

#### Demerits
- Security: It is open source so anyone can find weakness and penetrate in.
- Not suitable for large applications: Not highly modular and difficult to maintain
- Weak type: unexpected bug
- Poor Error Handling Method
- PHP is unable to handle large number of apps

### Print vs Echo
| **Aspect**                           | **echo**                                                       | **print**                                                  |
| ------------------------------------ | -------------------------------------------------------------- | ---------------------------------------------------------- |
| **Purpose**                          | Outputs data to the screen                                     | Outputs data to the screen                                 |
| **Syntax**                           | `echo "text";` or `echo("text");`                              | `print "text";` or `print("text");`                        |
| **Return Value**                     | No return value                                                | Returns 1 (can be used in expressions)                     |
| **Parameters**                       | Can take multiple parameters (rare usage)                      | Takes only one argument                                    |
| **Speed**                            | Marginally faster                                              | Slightly slower than `echo`                                |
| **Usage Example**                    | `php<br>echo "Hello world!";<br>echo "PHP is fun!";<br>`       | `php<br>print "Hello world!";<br>print "PHP is fun!";<br>` |
| **Example with Multiple Parameters** | `php<br>echo "This ", "string ", "uses multiple parameters.";` | Not supported; `print` takes only one argument             |

#### **Example Usage:**

#### **Using `echo`:**

`echo "<h2>PHP is Fun!</h2>"; echo "Hello world!<br>"; echo "I'm about to learn PHP!<br>"; echo "This ", "string ", "was ", "made ", "with multiple parameters.";`
#### **Using `print`:**

`print "<h2>PHP is Fun!</h2>"; print "Hello world!<br>"; print "I'm about to learn PHP!<br>";`


#### Escape-Sequence Replacements  
`\n` is replaced by the newline character  
`\r` is replaced by the carriage-return character  
`\t` is replaced by the tab character  
`\$` is replaced by the dollar sign itself ($)  
`\"` is replaced by a single double-quote (")  
`\\ `is replaced by a single backslash (\)

### Constants

| **Topic**                        | **Details**                                                                                                                                                                                                                                   |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Definition**                   | Constants are like variables but cannot be changed or undefined once defined.                                                                                                                                                                 |
| **Naming Rules**                 | - Must start with a **letter** or **underscore**.  <br>- No `$` sign before the constant name.                                                                                                                                                |
| **Scope**                        | Constants are **global** by default and can be accessed anywhere in the script.                                                                                                                                                               |
| **Creation Syntax**              | `define(name, value, case-insensitive)`                                                                                                                                                                                                       |
| **Parameters**                   | - **name**: The name of the constant.  <br>- **value**: The value assigned to the constant.  <br>- **case-insensitive**: Optional. Defaults to `false`. Allows the constant name to be case-insensitive.                                      |
| **Example 1 (Basic)**            | `php<br>define("GREETING", "Welcome to GSFCU!");<br>echo GREETING;<br>`  <br>**Output:** `Welcome to GSFCU!`                                                                                                                                  |
| **Example 2 (Case-Insensitive)** | `php<br>define("GREETING", "Welcome to GSFCU!", true);<br>echo greeting;<br>`  <br>**Output:** `Welcome to GSFCU!`  <br>(Case-insensitive constants are **deprecated** as of PHP 7.3.0)                                                       |
| **Constants in Functions**       | Constants can be used inside functions even if they are defined outside. Example:  <br>`php<br>define("GREETING", "Welcome to GSFCU!");<br>function myTest() {<br> echo GREETING;<br>}<br>myTest();<br>`  <br>**Output:** `Welcome to GSFCU!` |
#### **Key Points:**

1. **Immutable**: Once a constant is defined, its value cannot be changed.
2. **Global Scope**: Constants can be accessed globally, including within functions and classes.
3. **Case Sensitivity**: By default, constant names are **case-sensitive**. Using **case-insensitive** constants is discouraged in modern PHP versions.
### **Practical Uses:**

- Defining configuration values (e.g., database credentials).
- Setting fixed values that should not change during execution (e.g., site name, version number).

### Variable Scope:  
Scope can be defined as the range of availability a variable has to the program in which it is declared. PHP variables can be one of four scope types −  
1. Local Variables    
2. Global Variables  
3. Function Parameters
4. Static Variables

### **Variables vs Constants in PHP**

| **Aspect**           | **Variable**                                                                                                                                     | **Constant**                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **Definition**       | A **container** for storing data that can change during script execution.                                                                        | An **identifier** for a fixed value that cannot be changed once defined.                                                |
| **Syntax**           | `$variableName = value;`                                                                                                                         | `define("CONSTANT_NAME", value);`                                                                                       |
| **Naming Rules**     | - Must start with a **letter** or **underscore**.  <br>- Can include **letters, numbers, and underscores**.  <br>- Must start with a **$** sign. | - Must start with a **letter** or **underscore**.  <br>- No `$` sign before the name.  <br>- Case-sensitive by default. |
| **Value Change**     | Can be **updated** or **reassigned** any number of times.                                                                                        | Cannot be changed or undefined once set.                                                                                |
| **Scope**            | Local by default but can be made global using `global` keyword or `$GLOBALS`.                                                                    | **Global scope** by default; accessible from any part of the script, including functions.                               |
| **Data Types**       | Can hold any data type (string, integer, array, etc.).                                                                                           | Can hold any data type (string, integer, array, etc.).                                                                  |
| **Memory Usage**     | Variables occupy memory that can be released or changed.                                                                                         | Constants retain their memory throughout execution.                                                                     |
| **Case Sensitivity** | Variable names are **case-sensitive** (`$var` and `$VAR` are different).                                                                         | Constant names are **case-sensitive** by default.  <br>Case-insensitive constants are deprecated (PHP 7.3+).            |
| **Usage Example**    | `php<br>$greeting = "Hello World!";<br>echo $greeting;<br>`                                                                                      | `php<br>define("GREETING", "Hello World!");<br>echo GREETING;<br>`                                                      |
| **Common Uses**      | Storing data that may change (e.g., user input, calculations).                                                                                   | Storing fixed values (e.g., configuration settings, site URLs).                                                         |
#### **Key Differences:**
1. **Mutability:**
    
    - **Variable:** Mutable, can be reassigned.
    - **Constant:** Immutable, cannot be changed once defined.
2. **Scope:**
    
    - **Variable:** Local by default, can be made global.
    - **Constant:** Global by default.
3. **Declaration:**
    
    - **Variable:** Declared using `$`.
    - **Constant:** Declared using `define()` or `const` (in classes).
4. **Performance:**
    
    - Constants are generally more memory-efficient for values that do not change.
  ---

***Unset ()***: Destroy variables  
`unset ($var)`

**var_dump**: displays detailed information about one or more variables. For an array, it shows:
- The data type
- The length of the array
- Each element with its index, data type, and value.
`var_dump($var)` 

***gettype()***: used to get the datatype of a variable.  
`gettype(var_name)`

***settype()***:used to set the type of a variable. 
`settype(var_name,var_type)`  
Return Value: TRUE on success or FALSE on failure

***is_int() Function***: used to test whether the type of the specified variable is an integer or not.  
`is_int(var_name)`  
Return Value:  TRUE if var_name is an integer or FALSE otherwise

***is_numeric() Function***:  The is_numeric() function is used to test whether the type of the specified variable is numeric or not.  
`is_numeric(var_name)`  
Return Value:  TRUE if var_name is a number or a numeric string, FALSE otherwise

***is_float() Function***: The is_float() function is used to test whether the type of the specified variable is float or not.  
`is_float(var_name)`  
Return Value: TRUE if var_name is float or FALSE otherwise

***is_string() Function***: used to test whether the type of the specified variable is a string or not. 
`is_string(var_name)`  
Return Value: TRUE if var_name is a string or FALSE otherwise


### Data Types
- String
- Integer
- Float (floating point numbers - also called double)
-  Boolean
- Array `$cars = array("Volvo","BMW","Toyota");`
- Object
- NULL
- Resource: not an actual data type. It is the storing of a reference to functions and resources external to PHP. A common example of using the resource data type is a database call.

### **Superglobals Overview**

**Superglobals** are predefined variables in PHP that are accessible globally, regardless of scope. They can be accessed from any function, class, or file without needing to declare them as global.

**PHP Superglobals List:**
- `$GLOBALS`
- `$_SERVER`
- `$_REQUEST`
- `$_POST`
- `$_GET`
#### **1. `$GLOBALS`**

- **Purpose:** Access global variables from anywhere in the script.
- **Storage:** PHP stores all global variables in an array called `$GLOBALS[index]`.
##### **Example:**
`<?php $x = 75; $y = 25; function addition() {     $GLOBALS['z'] = $GLOBALS['x'] + $GLOBALS['y']; } addition(); echo $z;  // Output: 100 ?>`

#### **2. `$_SERVER`**

- **Purpose:** Contains information about headers, paths, and script locations.
- **Common Elements:**
    - `$_SERVER['PHP_SELF']`: Returns the filename of the currently executing script.
    - `$_SERVER['SERVER_NAME']`: Returns the name of the server.
    - `$_SERVER['HTTP_HOST']`: Returns the HTTP host.
    - `$_SERVER['HTTP_REFERER']`: Returns the URL of the referring page.
##### **Example:**
`<?php echo $_SERVER['PHP_SELF'];     // Output: /current_script.php echo "<br>"; echo $_SERVER['SERVER_NAME'];  // Output: localhost echo "<br>"; echo $_SERVER['HTTP_HOST'];    // Output: localhost echo "<br>"; ?>`

#### **3. `$_REQUEST`**

- **Purpose:** Collects data from an HTML form, regardless of whether the form uses `GET` or `POST` method.
- **Data Source:** Combines data from `$_GET`, `$_POST`, and `$_COOKIE`.
##### **Example:**
`<?php $name = $_REQUEST['fname']; echo $name; ?>`

- If the form uses either method and has an input named `fname`, the value will be retrieved.

#### **4. `$_POST`**

- **Purpose:** Collects form data submitted via the `POST` method.
- **Common Use:** Securely handles form data.
##### **Example:**
`<?php $name = $_POST['fname']; echo $name; ?>`

- **Note:** Data sent via `POST` is not displayed in the URL, making it suitable for sensitive information.

#### **5. `$_GET`**

- **Purpose:** Collects form data submitted via the `GET` method.
- **Common Use:** Retrieves data appended to the URL.
##### **Example:**
`<?php $subject = $_GET['subject']; echo $subject; ?>`

- **Note:** Data is visible in the URL (e.g., `example.com?subject=PHP`), so it is less secure for sensitive data.

## **Summary Table:**

| **Superglobal** | **Description**                                 | **Typical Usage**                                       |
| --------------- | ----------------------------------------------- | ------------------------------------------------------- |
| **`$GLOBALS`**  | Accesses global variables throughout the script | Accessing variables declared outside a function.        |
| **`$_SERVER`**  | Provides server and execution environment info  | Accessing server details like script name or host.      |
| **`$_REQUEST`** | Collects data from `GET`, `POST`, and `COOKIE`  | Collecting form data regardless of method used.         |
| **`$_POST`**    | Collects form data sent via `POST` method       | Handling form submissions securely (e.g., login forms). |
| **`$_GET`**     | Collects form data sent via `GET` method        | Handling query strings in URLs (e.g., search results).  |

### The switch Statement  
Use the switch statement to select one of many blocks of code to be executed.

```
switch (n) {
	case label1:  
		code to be executed if n=label1;
	break; 
	case label2:
		code to be executed if n=label2;
	break;
	default:
		code to be executed if n is different from all labels;
}
```

### foreach Loop  
The foreach loop works only on arrays, and is used to loop through each key/value pair in an array.
`foreach ($array as $value) {
`code to be executed; 
`} 
```
<?php
$subject = array("Java", "Php", ".Net", "Python");

foreach ($subject as $value) {  
echo "$value <br>";  
}
?>
```

### **Overview of Arrays in PHP**

An **array** stores multiple values under a single variable name. Arrays are created using the `array()` function or shorthand syntax (`[]`).

**Types of Arrays in PHP:**

1. **Numeric/Indexed Arrays**: Arrays with a numeric index.
2. **Associative Arrays**: Arrays with named keys.
3. **Multidimensional Arrays**: Arrays containing one or more arrays.

---

### **1. Numeric/Indexed Arrays**

- **Definition**: Arrays where each element is assigned an index number starting from 0.

**Ways to Create Indexed Arrays:**

- **Method 1: Automatic Index Assignment**
        `$numbers = array(1, 2, 3, 4, 5);`
    
- **Method 2: Manual Index Assignment**
      `$numbers[0] = 1; $numbers[1] = 2; $numbers[2] = 3;`
    

**Accessing Array Elements:**
`<?php $subject = array("Java", "Php", ".Net"); echo "I like " . $subject[0] . ", " . $subject[1] . " and " . $subject[2] . "."; ?>`

**Getting the Length of an Array:**

- Use the `count()` function:  
    `$subject = array("Java", "Php", ".Net"); echo count($subject);  // Output: 3`
    

**Looping Through an Indexed Array:**

- Using a `for` loop:
```
    <?php $subject = array("Java", "Php", ".Net"); 
    arrlength = count($subject);
    for ($x = 0; $x < $arrlength; $x++) {
    echo $subject[$x];     
    echo "<br>"; } ?> 
```
### **2. Associative Arrays**

- **Definition**: Arrays where each element is associated with a named key.

**Ways to Create Associative Arrays:**

- **Method 1: Using `array()` function with key-value pairs:**
    `$subject = array("P" => "PHP", "C" => "Computer Networks", "M" => "Maths");`
    
- **Method 2: Assigning values directly to keys:**
    `$subject['P'] = "PHP"; $subject['C'] = "Computer Networks";`
    

**Accessing Elements in an Associative Array:**
`<?php $subject['P'] = "PHP"; $subject['C'] = "Computer Networks"; echo "My favourite subject is " . $subject['P']; ?>`

### **Summary Table:**

| **Array Type**             | **Description**                                   | **Example**                                  |
| -------------------------- | ------------------------------------------------- | -------------------------------------------- |
| **Indexed Array**          | Stores values with numeric indices starting at 0. | `$numbers = array(1, 2, 3);`                 |
| **Associative Array**      | Uses named keys to store values.                  | `$subject = array("P" => "PHP");`            |
| **Multidimensional Array** | Contains one or more arrays within an array.      | `$matrix = array(array(1, 2), array(3, 4));` |

---

### PHP The global Keyword
The global keyword is used to access a global variable from within a function. To do this, use the global keyword before the variables (inside the function) as below. (Alternatively use `$GLOBALS`) 
```
<?php

$x = 5;  
$y = 10;  
function myTest() {

global $x, $y;

$y = $x + $y; }

myTest();

echo $y; // outputs 15 ?>
```

Output: 15

### PHP The static Keyword
Normally, when a function is completed, all of its variables are deleted. However, sometimes we want a local variable NOT to be deleted. We need it for a further job. To do this, use the static keyword when you first declare the variable:  
```
<?php

function myTest() {

static $x = 0; echo $x; $x++;

} myTest(); myTest();

?>
```
	Output
	0
	1
---
### **Functions and Use Cases**

| **Function**    | **Description**                                | **Syntax Example**                       | **Output**       |
| --------------- | ---------------------------------------------- | ---------------------------------------- | ---------------- |
| `abs()`         | Returns the absolute value                     | `abs(-3.1)`                              | `3.1`            |
| `ceil()`        | Rounds up to the nearest integer               | `ceil(15.85)`                            | `16`             |
| `floor()`       | Rounds down to the nearest integer             | `floor(15.85)`                           | `15`             |
| `round()`       | Rounds to the nearest integer (with precision) | `round(15.85, 1)`                        | `15.9`           |
| `sqrt()`        | Returns the square root                        | `sqrt(16)`                               | `4`              |
| `pow()`         | Raises a base to a power                       | `pow(3, 2)`                              | `9`              |
| `strlen()`      | Returns the length of a string                 | `strlen("Welcome")`                      | `7`              |
| `strrev()`      | Reverses a string                              | `strrev("SYBCA")`                        | `ACBYS`          |
| `strpos()`      | Finds position of a substring                  | `strpos("Welcome", "GSFCU")`             | `11`             |
| `str_replace()` | Replaces text within a string                  | `str_replace("GSFCU", "PHP", "Welcome")` | `Welcome to PHP` |
| `strtoupper()`  | Converts string to uppercase                   | `strtoupper("welcome")`                  | `WELCOME`        |
| `strtolower()`  | Converts string to lowercase                   | `strtolower("WELCOME")`                  | `welcome`        |
| `str_repeat()`  | Repeats a string                               | `str_repeat("*", 3)`                     | `***`            |
| `substr()`      | Extracts part of a string                      | `substr("Testing", 1, 4)`                | `est`            |

---
### **Working with Dates and Time**

### **1. Formatting Dates and Times with `date()` Function**

The `date()` function formats system dates and times, converting timestamps into readable formats.

**Syntax:**

```php
date(format[, timestamp])
```

#### **Commonly Used Date/Time Format Characters:**

- **`d`**: Day of the month (01 to 31)
- **`j`**: Day of the month without leading zero (1 to 31)
- **`m`**: Month number (01 to 12)
- **`n`**: Month number without leading zero (1 to 12)
- **`y`**: Year (last two digits)
- **`Y`**: Year (four digits)
- **`l`**: Full weekday name (e.g., Monday)
- **`w`**: Day of the week (0 for Sunday, 6 for Saturday)
- **`F`**: Full month name (e.g., January)
- **`M`**: Abbreviated month name (e.g., Jan)
- **`H`**: 24-hour format (00 to 23)
- **`h`**: 12-hour format with leading zeros (01 to 12)
- **`i`**: Minutes with leading zeros (00 to 59)
- **`s`**: Seconds with leading zeros (00 to 59)
- **`a`**: Lowercase ante meridiem (am) or post meridiem (pm)

#### **Examples:**

```php
echo "Today is " . date("Y/m/d") . "<br>"; // Output: Today is 2024/08/25
echo "Today is " . date("Y.m.d") . "<br>"; // Output: Today is 2024.08.25
echo "Today is " . date("Y-m-d") . "<br>"; // Output: Today is 2024-08-25
```

#### **Display Current Time:**

```php
echo "The time is " . date("h:i:sa"); // Output: The time is 02:30:45pm
```

### **2. Creating Timestamps with `mktime()` Function**

The `mktime()` function returns the Unix timestamp for a given date. It calculates the number of seconds since the Epoch (January 1, 1970, 00:00:00 GMT).

**Syntax:**

```php
mktime(hour, minute, second, month, day, year)
```

#### **Example:**

```php
$d = mktime(0, 0, 0, 1, 26, 2021);
echo "Republic day - " . date("Y/m/d", $d) . "<br>"; // Output: Republic day - 2021/01/26
```
### **3. Converting Strings to Dates with `strtotime()` Function**

The `strtotime()` function converts a human-readable date string into a Unix timestamp.

**Syntax:**

```php
strtotime(time, now)
```

#### **Example:**

```php
$d = strtotime("26 January 2021");
echo "Created date is " . date("Y-m-d h:i:sa", $d); // Output: Created date is 2021-01-26 12:00:00am
```

### **4. Additional Useful Functions**

#### **Removing Whitespace with `trim()` Function**

Removes whitespace (or predefined characters) from both sides of a string.  
**Syntax:**

```php
trim(string[, charlist])
```

#### **Example:**

```php
$str = "   Testing   ";  
echo "*" . trim($str) . "*";  // Output: *Testing*
```

#### **Extracting Part of a String with `substr()` Function**

Extracts a substring from a given string.  
**Syntax:**

```php
substr(string, start, length)
```

#### **Example:**

```php
echo substr("Welcome to GSFCU", 5);      // Output: me to GSFCU  
echo substr("Welcome to GSFCU", 0, 6);   // Output: Welcom  
```

### **Summary: Date/Time Functions Overview**

| **Function**  | **Description**                               | **Example**                    | **Output**   |
| ------------- | --------------------------------------------- | ------------------------------ | ------------ |
| `date()`      | Formats system date and time                  | `date("Y-m-d")`                | `2024-08-25` |
| `mktime()`    | Returns a timestamp for a specific date       | `mktime(0, 0, 0, 1, 26, 2021)` | `1611619200` |
| `strtotime()` | Converts a date string to a timestamp         | `strtotime("26 January 2021")` | `1611619200` |
| `trim()`      | Removes whitespace from both ends of a string | `trim(" Testing ")`            | `Testing`    |
| `substr()`    | Extracts part of a string                     | `substr("Welcome", 0, 4)`      | `Welc`       |

---
### **What is a Regular Expression?**

A **regular expression** (regex or regexp) is a sequence of characters that forms a search pattern. It's used to find and manipulate strings based on specific patterns. You can use regular expressions for various tasks, such as searching, replacing, and validating text.
### **Regular Expression Syntax**

In PHP, regular expressions consist of:

1. **Delimiters**: Characters that enclose the pattern (e.g., `/pattern/`).
2. **Pattern**: The sequence of characters you want to search for.
3. **Modifiers**: Optional flags that modify the search behavior.

**Example:**

```php
$pattern = "/GSFCU/i";
```

- **`/`**: Delimiters
- **`GSFCU`**: Pattern
- **`i`**: Modifier (case-insensitive)

### **Regular Expression Functions**

| **Function**           | **Description**                                                              |
| ---------------------- | ---------------------------------------------------------------------------- |
| **`preg_match()`**     | Checks if a pattern exists in a string and returns `1` if found, `0` if not. |
| **`preg_match_all()`** | Returns the number of times the pattern was found in a string.               |
| **`preg_replace()`**   | Replaces all occurrences of a pattern in a string with a new string.         |

### **Using `preg_match()`**
The `preg_match()` function checks if a pattern exists in a string.

**Example:**

```php
$str = "Visit GSFCU";
$pattern = "/gsfcu/i";  // Case-insensitive search
echo preg_match($pattern, $str);  // Output: 1 (pattern found)
```

### **Using `preg_match_all()`**
The `preg_match_all()` function finds all matches of a pattern in a string and returns the count.

**Example:**

```php
$str = "The rain in SPAIN falls mainly on the plains.";
$pattern = "/ain/i";  // Case-insensitive search for 'ain'
echo preg_match_all($pattern, $str);  // Output: 4 (4 occurrences)
```

### **Using `preg_replace()`**
The `preg_replace()` function replaces matched patterns with a new string.

**Example:**

```php
$str = "Visit Microsoft!";
$pattern = "/microsoft/i";  // Case-insensitive search
echo preg_replace($pattern, "GSFCU", $str);  // Output: "Visit GSFCU!"
```

### **Regular Expression Modifiers**
Modifiers change how the search is performed:

| **Modifier** | **Description**                                   |
| ------------ | ------------------------------------------------- |
| **`i`**      | Case-insensitive search                           |
| **`m`**      | Multi-line mode (anchors `^` and `$` match lines) |
| **`g`**      | Perform global replacement (not native to PHP)    |

### **Regular Expression Patterns**
**Brackets** (`[]`) are used to specify character ranges or options:

| **Expression** | **Description**                                                 |
| -------------- | --------------------------------------------------------------- |
| **`[abc]`**    | Match any one character inside the brackets (`a`, `b`, or `c`). |
| **`[^abc]`**   | Match any character **not** inside the brackets.                |
| **`[0-9]`**    | Match any digit from `0` to `9`.                                |

### **Metacharacters**
Special characters with predefined meanings:

| **Metacharacter** | **Description**                       |
| ----------------- | ------------------------------------- |
| **`               | `**                                   |
| **`^`**           | Match at the beginning of the string. |
| **`$`**           | Match at the end of the string.       |

### **Quantifiers**
Quantifiers define how many times a character or group should be matched:

| **Quantifier** | **Description**                        |
| -------------- | -------------------------------------- |
| **`n+`**       | Match one or more occurrences of `n`.  |
| **`n*`**       | Match zero or more occurrences of `n`. |
| **`n?`**       | Match zero or one occurrence of `n`.   |
| **`n{x}`**     | Match exactly `x` occurrences of `n`.  |

### **Grouping with Parentheses `()`**
Parentheses group parts of a pattern and apply quantifiers to the entire group.

**Example:**
```php
$str = "Apples and bananas.";
$pattern = "/ba(na){2}/i";  // Match 'ba' followed by 'na' twice
echo preg_match($pattern, $str);  // Output: 1
```

### **PHP Regex Functions**

| **Function**           | **Example**                           | **Description**                                 |
| ---------------------- | ------------------------------------- | ----------------------------------------------- |
| **`preg_match()`**     | `preg_match("/abc/i", $str)`          | Check if the pattern exists in the string.      |
| **`preg_match_all()`** | `preg_match_all("/abc/i", $str)`      | Count all matches of the pattern in the string. |
| **`preg_replace()`**   | `preg_replace("/abc/i", "xyz", $str)` | Replace all pattern matches with a new string.  |

---
### **PHP File Handling**

### **Opening a File with `fopen()`**
The `fopen()` function opens a file or URL and returns a resource handle. It requires two arguments:

- **`$filename`**: The file path.
- **`$mode`**: The file mode (e.g., read-only, write-only).

**Syntax:**

```php
$handle = fopen(string $filename, string $mode);
```

**Example:**

```php
$handle = fopen("c:\\wamp\\www\\textfile.txt", "r");
```

### **PHP File Modes**

| **Mode** | **Description**                                                                                                    |
| -------- | ------------------------------------------------------------------------------------------------------------------ |
| **`r`**  | Opens a file in **read-only** mode. The file pointer is at the beginning of the file.                              |
| **`w`**  | Opens a file in **write-only** mode. The file is truncated to zero length. Creates a new file if it doesn't exist. |
| **`a`**  | Opens a file in **write-only** mode. The file pointer is at the end. Creates a new file if it doesn't exist.       |

### **Closing a File with `fclose()`**
The `fclose()` function closes an open file handle.

**Syntax:**

```php
fclose($handle);
```

**Example:**

```php
$handle = fopen("testfile.txt", "r");
fclose($handle);  // Closes the file
```

### **Reading Files in PHP**
PHP provides several functions for reading files:

| **Function**  | **Description**                                     |
| ------------- | --------------------------------------------------- |
| **`fread()`** | Reads a specified length of characters from a file. |
| **`fgets()`** | Reads a single line from a file.                    |
| **`fgetc()`** | Reads a single character from a file.               |
### **Using `fread()`**
The `fread()` function reads the contents of a file.  
**Syntax:**

```php
$string = fread(resource $handle, int $length);
```

**Example:**

```php
$filename = "c:\\wamp\\www\\testfile.txt";
$handle = fopen($filename, "r");
$contents = fread($handle, filesize($filename));
echo $contents;
fclose($handle);
```

### **Using `fgets()`**
The `fgets()` function reads a single line from a file. Use it in a loop to read all lines.

**Syntax:**

```php
$string = fgets(resource $handle, int $length);
```

**Example:**

```php
$fp = fopen("c:\\wamp\\www\\testfile.txt", "r");
echo fgets($fp);  // Reads the first line
fclose($fp);
```

**Reading multiple lines:**

```php
$fp = fopen("testfile.txt", "r");
while (!feof($fp)) {
    echo fgets($fp);
}
fclose($fp);
```

### **Using `fgetc()`**
The `fgetc()` function reads one character at a time. Useful in loops for character-by-character processing.

**Syntax:**

```php
$char = fgetc(resource $handle);
```

**Example:**

```php
$fp = fopen("c:\\wamp\\www\\testfile.txt", "r");
while (!feof($fp)) {
    echo fgetc($fp);
}
fclose($fp);
```

### **Writing to Files with `fwrite()`**
The `fwrite()` function writes data to a file.

**Syntax:**

```php
[int] = fwrite(resource $handle, string $string [, int $length]);
```

**Example:**

```php
$fp = fopen("testfile.txt", "w");
fwrite($fp, "hello ");
fwrite($fp, "php file");
fclose($fp);
echo "File written successfully";
```

**Appending to a file:**  
Change the mode to `"a"` to append content:

```php
$fp = fopen("testfile.txt", "a");
fwrite($fp, "additional content");
fclose($fp);
```

### **Deleting Files with `unlink()`**
The `unlink()` function deletes a file.

**Syntax:**

```php
unlink(string $filename);
```

**Example:**

```php
unlink("data.txt");
echo "File deleted successfully";
```

### **Summary Table: File Handling Functions**

| **Function**   | **Description**                               | **Example**                                     |
| -------------- | --------------------------------------------- | ----------------------------------------------- |
| **`fopen()`**  | Opens a file and returns a file handle.       | `$handle = fopen("file.txt", "r");`             |
| **`fclose()`** | Closes an open file handle.                   | `fclose($handle);`                              |
| **`fread()`**  | Reads a specified length of data from a file. | `$data = fread($handle, filesize("file.txt"));` |
| **`fgets()`**  | Reads a single line from a file.              | `$line = fgets($handle);`                       |
| **`fgetc()`**  | Reads a single character from a file.         | `$char = fgetc($handle);`                       |
| **`fwrite()`** | Writes data to a file.                        | `fwrite($handle, "text");`                      |
| **`unlink()`** | Deletes a file.                               | `unlink("file.txt");`                           |

---

### **MySQL**
**What is MySQL?**
- **MySQL** is an open-source Relational Database Management System (RDBMS) based on SQL (Structured Query Language).
- It stores data in **tables**, which are organized into **columns** and **rows**.
- MySQL is widely used for web applications, including **e-commerce**, **data warehousing**, and **logging applications**.

#### **Key Features of MySQL:**
1. **Relational Database**: It manages data in the form of tables.
2. **Ease of Use**: Simple SQL commands for database management.
3. **Security**: Data security layer and encrypted passwords.
4. **Client/Server Architecture**: Runs on a server and can be accessed by clients.
5. **Free**: Open-source and free to download and use.
6. **Scalable**: Handles large amounts of data, up to 8 TB.
7. **Speed**: Known for its fast performance.
8. **Cross-Platform**: Compatible with multiple operating systems.
9. **Transactional Support**: Supports transactions with rollback and commit.
10. **High Performance**: Fast, reliable, and cost-effective due to its storage engine architecture.
11. **High Productivity**: Supports triggers, stored procedures, and views for efficient development.
12. **Platform Independent**: Works across various operating systems.
13. **GUI Tool**: Provides **MySQL Workbench** for easy database management with a graphical interface.
14. **Dual Password Support**: MySQL version 8.0 provides support for dual passwords: one is the current password, and another is a secondary password.
##### **Additional Details:**
- MySQL is supported and maintained by **Oracle Corporation**.
- It uses **standard SQL**, which makes it accessible for various applications.
- Ideal for both **small** and **large applications**.

### **Merits of MySQL:**

1. **Data Security**:
    - MySQL is known for its strong data security features, making it suitable for high-security applications like **e-commerce** and **web applications** (e.g., WordPress, Facebook, Twitter).
    - Supports **transactional processing** with features like **ACID compliance**, which ensures data integrity.

2. **On-Demand Scalability**:
    - MySQL can scale efficiently, handling **massive data warehouses** and terabytes of data. It is capable of growing with the business needs.

3. **High Performance**:
    - MySQL is optimized for high-speed processing and performance, which is essential for applications with **high query volume** or **transaction-heavy systems** (e.g., e-commerce platforms).

4. **Round-the-Clock Uptime**:
    - Offers 24/7 uptime, ensuring **high availability** through solutions like **cluster servers** and **master/slave replication** for load balancing and failover.

5. **Comprehensive Transactional Support**:
    - MySQL is a powerful transactional database system that ensures data consistency and supports instant **deadlock identification** and **referential integrity**.

6. **Complete Workflow Control**:
    - MySQL offers easy installation and configuration, with **self-management features** for automating tasks like database expansion, data design, and administration.
      
7. **Reduced Total Cost of Ownership**:
    - **Open-source** and free, MySQL helps reduce costs for enterprises by eliminating licensing fees and enabling cost-effective database management.

### **Demerits of MySQL / Disadvantages:**

1. **Limited Support for Features in Older Versions**:    
    - MySQL versions before **5.0** lack support for advanced features like **roles**, **commit** support, and **stored procedures**, limiting functionality in some cases.

2. **Limited Support for Very Large Databases**: 
    - Compared to other RDBMS like **Oracle**, MySQL may not handle **very large databases** as efficiently, particularly when dealing with vast datasets that exceed typical limits.

3. **Inefficient Transaction Handling**:
    - MySQL may struggle with **transaction handling** in complex environments, leading to **data corruption** in certain cases.

4. **Lack of Advanced Development Tools**:
        - Compared to paid databases like **Oracle**, MySQL lacks robust **development and debugging tools**, making it less suitable for highly complex enterprise applications.

5. **Lack of SQL Check Constraints**:    
    - MySQL does not support **SQL check constraints**, which can be a limitation for applications that require strict validation of data integrity at the database level.

## **DataTypes**
### **Numeric Data Types**

| **Data Type**    | **Description**                                                                                                                        | **Maximum Size**                               | **Explanation**                                                   |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------- |
| **TINYINT**      | Can be signed or unsigned. Signed range: -128 to 127, unsigned range: 0 to 255.                                                        | 1 byte                                         | Storage size: 1 byte.                                             |
| **SMALLINT**     | Can be signed or unsigned. Signed range: -32768 to 32767, unsigned range: 0 to 65535.                                                  | 2 bytes                                        | Storage size: 2 bytes.                                            |
| **INT**          | Can be signed or unsigned. Signed range: -2147483648 to 2147483647, unsigned range: 0 to 4294967295.                                   | 4 bytes                                        | Storage size: 4 bytes.                                            |
| **BOOL/BOOLEAN** | Stores true or false. 1 represents true, 0 represents false.                                                                           | 1 byte                                         | Boolean values are treated as integers (0 and 1).                 |
| **FLOAT(m,d)**   | A floating-point number. m is the total number of digits and d is the number of digits after the decimal point. It cannot be unsigned. | Varies                                         | Default is (10, 2), meaning 10 total digits and 2 decimal places. |
| **YEAR**         | Represents a year with 2 or 4 digits.                                                                                                  | 2 or 4 digits                                  | Default is 4 digits, shown as 'yyyy'.                             |
| **DATE**         | Stores dates in 'yyyy-mm-dd' format.                                                                                                   | '1000-01-01' to '9999-12-31'                   | Displays as 'yyyy-mm-dd'.                                         |
| **DATETIME**     | Stores date and time in 'yyyy-mm-dd hh:mm:ss' format.                                                                                  | '1000-01-01 00:00:00' to '9999-12-31 23:59:59' | Displays as 'yyyy-mm-dd hh:mm:ss'.                                |

### **String Data Types**

|**Data Type**|**Maximum Size**|**Explanation**|
|---|---|---|
|**CHAR(size)**|Max 255 characters|Fixed-length string. Spaces are padded on the right to meet size.|
|**VARCHAR(size)**|Max size of 65,535 characters|Variable-length string with the specified size.|
|**TEXT(size)**|Max size of 65,535 characters|Stores text data, allowing larger amounts of text.|

### **MySQL Constraints**

| **Constraint**     | **Description**                                                                                                                                    |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NOT NULL**       | Specifies that the column cannot have NULL or empty values.                                                                                        |
| **UNIQUE**         | Ensures that all values in the column are unique.                                                                                                  |
| **CHECK**          | Ensures that the value inserted into a column satisfies a given condition.                                                                         |
| **DEFAULT**        | Sets a default value for a column when no value is specified during insertion.                                                                     |
| **PRIMARY KEY**    | Identifies each record in a table uniquely. A table can only have one primary key, and the column cannot be null or empty.                         |
| **AUTO_INCREMENT** | Automatically generates a unique number when a new record is inserted into the table, usually used for primary key columns.                        |
| **ENUM**           | Defines a list of permitted values for a column, allowing only one of the specified values to be selected. Uses numeric indexes for string values. |
| **INDEX**          | Creates indexes to speed up retrieval and search operations. Can be created on one or more columns.                                                |
| **FOREIGN KEY**    | Links two tables together, referencing the primary key of another table to ensure referential integrity.                                           |

---
# Unit 5: Database Programming and PHP

## MySQL Functions in PHP

### 1. Database Connection
Creating a connection to a MySQL database is the first step in database programming with PHP. The primary function used is `mysqli_connect()`.

Syntax:
```php
mysqli_connect(servername, username, password, databasename)
```

Key Parameters:
- **Servername**: Where the database is hosted (default is localhost)
- **Username**: Database login username (default is root)
- **Password**: Database login password (default is empty)
- **Databasename**: Name of the specific database to connect to

Example of Connection:
```php
<?php
$con = mysqli_connect("localhost", "root", "", "sybca");
if (!$con)
    echo "Error connecting the database !!!";
else {
    // Successful connection code
}
?>
```

### 2. Closing Database Connection
Connections can be closed manually using `mysqli_close()` or will automatically close when the script ends.

```php
mysqli_close($con);
```

### 3. Executing Queries
The `mysqli_query()` function is used to execute SQL queries. It returns:
- Query handle for SELECT queries
- TRUE/FALSE for other queries (INSERT, UPDATE, DELETE)
- FALSE if the query fails

Example:
```php
$ins = "INSERT INTO student VALUES ('1', 'xyz', 'sybca', 'GSFCU')";
mysqli_query($con, $ins);
```

### 4. Getting Number of Rows
`mysqli_num_rows()` returns the number of rows in a recordset from a SELECT query.

```php
$sel = "SELECT * FROM student";
$result = mysqli_query($con, $sel);
echo mysqli_num_rows($result); // Outputs total number of rows
```

### 5. Fetching Rows
`mysqli_fetch_row()` retrieves rows from a recordset.

Example:
```php
$result = mysqli_query($con, $sel);
while ($row = mysqli_fetch_row($result)) {
    echo $row[0] . "<br>"; // First column
    echo $row[1] . "<br>"; // Second column
    // and so on...
}
```

### 6. Selecting Database
`mysqli_select_db()` can be used to select a specific database after connection.

```php
mysqli_select_db($con, "sybca");
```

## Report Generation
PHP and MySQL can generate dynamic reports by fetching data and displaying it in HTML tables.

Example:
```php
$result = mysqli_query($con, "SELECT * FROM student");
echo "<table border='1'>";
while ($row = mysqli_fetch_row($result)) {
    echo "<tr>";
    echo "<td>$row[0]</td>"; // Roll Number
    echo "<td>$row[1]</td>"; // Student Name
    echo "</tr>";
}
echo "</table>";
```

## Cookies in PHP

### What are Cookies?
- Small text files stored on user's computer
- Can store about 4KB of data
- Used for tracking user information
- **Warning**: Do not store sensitive data in cookies

### Setting Cookies
Use `setcookie()` function before any HTML output.

Syntax:
```php
setcookie(name, value, expires)
```

Example:
```php
setcookie("username", "John Carter", time()+30*24*60*60);
```

### Accessing Cookies
Use the `$_COOKIE` superglobal variable:

```php
if(isset($_COOKIE["username"])) {
    echo "Hi " . $_COOKIE["username"];
} else {
    echo "Welcome Guest!";
}
```

### Removing Cookies
Set the expiration to a past timestamp:

```php
setcookie("username", "", time()-3600);
```

## PHP Sessions

### What are Sessions?
- Store information on the server, not on user's computer
- Provides better security compared to cookies
- Each user is identified by a unique Session ID (SID)
- Data persists across multiple pages

### Starting a Session
Use `session_start()` to begin a session:

```php
session_start(); // Must be called before any output
```

### Storing Session Data
Use `$_SESSION` superglobal array:

```php
$_SESSION["name"] = "Peter";
```

### Accessing Session Data
```php
session_start();
echo "Hello " . $_SESSION["name"];
```

### Removing Session Data
- Remove specific data: `unset($_SESSION["key"])`
- Destroy entire session: `session_destroy()`

## Key Takeaways
1. PHP provides robust functions for database interaction
2. Cookies and sessions are powerful for maintaining user state
3. Always prioritize security when storing user data
4. Sessions are preferred over cookies for sensitive information
