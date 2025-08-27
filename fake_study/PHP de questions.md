
### **Unit 1: Introduction to PHP**

#### **Basic Concepts**

1. What does PHP stand for? How is it used?
2. What are the key features that make PHP popular for web development?

#### **History and Versions**

3. Who created PHP and when? What was its original purpose?
4. What are the key differences between PHP 4, PHP 5, PHP 7, and PHP 8?

#### **PHP Structure and Syntax**

5. What is the general structure of a PHP script? How is PHP code differentiated from HTML?
6. Explain the difference between `echo` and `print` in PHP.
7. How do you escape special characters in PHP? Provide examples.

#### **Variables and Data Types**

8. What rules must be followed when naming a PHP variable?
9. How do you destroy a variable in PHP?
10. What are the different data types supported by PHP? Give examples of each.

#### **Operators**

11. Describe the difference between arithmetic and comparison operators.
12. What is the purpose of the concatenation operator `.`? Provide an example.
13. Explain how logical operators such as `&&`, `||`, and `xor` work.

#### **Superglobal Variables**

14. What are PHP superglobal variables? Name and describe at least three of them.
15. How would you use `$_POST` and `$_GET` to retrieve form data?

---

### **Unit 2: PHP Basics**

#### **Control Structures**

1. Explain the difference between `if`, `if...else`, and `if...elseif...else` statements.
2. How does the `switch` statement work? Provide an example.

#### **Looping Structures**

3. Describe the difference between `while`, `do...while`, and `for` loops.
4. What is the purpose of the `foreach` loop? How is it used with arrays?

#### **Arrays**

5. What are the different types of arrays in PHP? Explain each with an example.
6. How can you find the length of an array? Write a code snippet.
7. Explain the difference between indexed and associative arrays.

#### **Functions**

8. How do you define and call a user-defined function in PHP?
9. What is function scope? Differentiate between local and global scope.
10. How does the `static` keyword work in functions? Provide an example.

### **Working with Numbers**

1. Explain the difference between the `ceil()` and `floor()` functions. Provide an example for each.
2. What does the `pow()` function do? How is it different from `sqrt()`?
3. How would you round a number to one decimal place in PHP?

### **Working with Strings**

4. How does the `strlen()` function work? When might you use it?
5. What is the purpose of `strrev()`? Write a code snippet to reverse the string "Hello World".
6. Describe how the `strpos()` function works and what it returns if the string is not found.
7. What is the difference between `strtoupper()` and `strtolower()`? Provide examples.
8. How does `str_replace()` work? Give an example where you replace "PHP" with "Java".

### **Working with Dates and Time**

9. How do you format the current date in the "YYYY-MM-DD" format using the `date()` function?
10. What is the `mktime()` function used for? Write a code snippet to create a timestamp for January 1, 2024.
11. What does the `strtotime()` function do? How would you convert "March 15, 2023" into a timestamp?

### **Creating Tables using PhpMyAdmin**

12. What steps do you follow to create a table using PhpMyAdmin?
13. How do you set a column to auto-increment in PhpMyAdmin?
14. What is the purpose of the `Index` option when creating a table column?

### **HTML Form Interaction**

15. What is the difference between the `POST` and `GET` methods in a form submission?
16. Write the syntax to retrieve form data using the `$_POST` superglobal.
17. How do you validate that a text field in a form is not empty using PHP?

### **Form Validation**

18. How would you check if a string contains only alphabets and whitespace in PHP?
19. Describe how to validate that a phone number field contains exactly 10 digits.
20. How can you check if a user clicked the submit button in a form?

### **Error Checking and Handling**

21. What is the purpose of the `die()` function in PHP? Provide an example.
22. How would you handle a scenario where a file does not exist using `file_exists()`?
23. Explain the different methods of error handling in PHP.

### **Regular Expressions**

24. What is a regular expression? Give an example of a simple regular expression to check if a string contains the word "PHP".
25. What is the difference between `preg_match()` and `preg_match_all()`?
26. How does the `preg_replace()` function work? Provide a code example that replaces all occurrences of "cat" with "dog".

### **File Handling**

27. How do you open a file in PHP for reading? What mode would you use?
28. What is the difference between the `fread()` and `fgets()` functions?
29. Write a code snippet to append data to an existing file using `fwrite()`.

---
### **Unit 4: Advanced PHP and Form Interaction**

#### **General Concepts**

1. What is MySQL, and what are its key features?
2. Describe at least three merits and three demerits of MySQL.
3. What are the differences between `CHAR` and `VARCHAR` data types in MySQL?

#### **Constraints and Data Types**

4. Explain the `NOT NULL` and `AUTO_INCREMENT` constraints in MySQL with examples.
5. What is the purpose of the `FOREIGN KEY` constraint in MySQL? Provide a use case.

#### **HTML Forms**

6. What is the difference between `GET` and `POST` methods in an HTML form?
7. How does the `<input type="radio">` differ from `<input type="checkbox">` in terms of functionality?
8. Write the syntax for creating a dropdown menu in HTML.

#### **SQL Commands**

9. Write an SQL query to insert a new student record into a table named `students` with columns `id`, `name`, and `class`.
10. What is the use of the `WHERE` clause in SQL? Provide an example of an `UPDATE` query using it.

---
### **Unit 5: Database Programming and PHP**

#### **MySQL Functions**

1. How do you establish a connection to a MySQL database using PHP? Write the syntax.
2. What does the `mysqli_close()` function do, and when should it be used?
3. How can you fetch all rows from a result set in PHP? Provide a sample code snippet.

#### **Report Generation**

4. Explain the steps involved in generating a table-based report using PHP and MySQL.

#### **Cookies**

5. What are cookies in PHP, and how are they different from sessions?
6. Write a PHP script to set a cookie named `user` with the value `JohnDoe`, valid for 7 days.

#### **Sessions**

7. What are the benefits of using sessions instead of cookies in PHP?
8. How do you destroy a session in PHP? Write the corresponding PHP code.

---
