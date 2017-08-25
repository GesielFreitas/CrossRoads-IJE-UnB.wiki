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
