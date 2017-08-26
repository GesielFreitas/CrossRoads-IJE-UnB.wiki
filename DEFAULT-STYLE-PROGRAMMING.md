### SUMARY
1. [Class, Functions and Variables Declarations](#head1)<br />
2. [Indent Style, braces and operators](#head2)<br />
3. [Methods](#head3)<br />
5. [Header Style](#head5)<br />
6. [Comments](#head6)<br />
7. [Exceptions](#head7)<br />
8. [Good habits](#head8)<br />
9. [Blank Lines](#head9)<br />

<a name="head1"></a>
## 1. Class, Functions and Variables Declarations:
###### [Summary](#summary1)

For declaration:
### 1.1. UpperCamelCase: this change the first letter should be upper case obligatorily, normally used in the statements:
* Class name
* Name Of Enums

#### Wrong
```C++
class gameobject{

}
```
```C++
class button {

}
```

#### Right
```C++
class GameObject{

}

```
```C++
class button {

}
```
#### Wrong enum

```C++
enum class udiostate {

}
```
#### right enum

```C++
enum class AudioState {

}
```

## 2. Indent Style, braces and operators

### 2.1. Indent Style

#### 2.1.1. Use 4 spaces per indentation level.

Wrong Example:

```C++
if ( foo ) {
  do_something();
}
```

Right Example:

```C++
if( foo ) {
    do_
}
```

### 2.2 Braces

When start a new code block use braces for emulating pure blocks.The opening brace must appear on the same line of the structure who contains it, separated by 2 blank spaces after its end. The closing brace must appear on the line after the block end.

Wrong Example:

```C++
void example( foo )
{
  ...
}
```

```C++
void example( foo ) {...}
```

Right Example:

```C++
void example( foo )  {
  ...
}
```


### 2.3 Operators

## 5.0 Header Style

### 5.1 The #define Guard

All header files should have #define guards to prevent multiple inclusion. The format of the symbol name should be <PROJECT>_<PATH>_<FILE>_H_.
To guarantee uniqueness, they should be based on the full path in a project's source tree.

Wrong example:

```#ifndef BAZ_H_
#define BAZ_H_

...

#endif  // BAZ_H_
```

Right example:

```#ifndef FOO_BAR_BAZ_H_
#define FOO_BAR_BAZ_H_

...

#endif  // FOO_BAR_BAZ_H_
```

## 6.0 Comments
### 6.1 Comments should be complete sentences 
### 6.2 All comments must have a blank line above before begins 
### 6.3 Comments must have a maximum of 75 characters per line 
### 6.4 Single line comments must be written with # (space) (comment) 
### 6.5 All comments must be idented with the code 
### 6.6 All comments must begin with first letter capitalized 
### 6.7 All comments must be written in English
Wrong Example:

```
# Loop to iterate in the range of table
  for (i in range 0,10) {
  ...
  };

#Imprimindo a interação
  std::cout << i ;
```

Right Example:

```  
  # Loop to iterate in the range of table

  for (i in range 0,10) {
  ...
  };

    # Printing the iterator

    std::cout << i ;
```

## 7. Exceptions

### 7.1. Assert liberally to document internal assumptions and invariants
Wrong Example:
```
assert(false);
```
Right Example:
```
assert( !variable );
```

### 7.2. Prefer to use exceptions to report errors
Reasons why exceptions is better than errors: 
* Exceptions can't be silently ignored;
* Exceptions propagate automatically;
* Exception handling removes error handling and recovery from the main line of control flow;
* Exception handling is better than the alternatives for reporting errors from constructors and operators.

### 7.3. Throw by value, catch by reference
Wrong Example:
```
catch( MyException& e ) {
    e.AppendContext("Passed through here");
throw e;
```
Right Example:
```
catch( MyException& e ) {
    e.AppendContext("Passed through here");
throw;
```

### 7.4. Avoid exception specifications
Wrong Example:
```
class Abc {
    virtual f() throw( X, Y, Z);
}; 
```
Right Example:
```
class MyDerived : public Abc {
    virtual f() throw( X, Y, Z);
};
```