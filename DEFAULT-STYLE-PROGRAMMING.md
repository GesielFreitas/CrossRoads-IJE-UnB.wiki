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
* Name Interfaces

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


#### Wrong

```
```C++
const int initial_pos = -600;

#### Right

```
```C++
const int INITIAL_POS = -600;



