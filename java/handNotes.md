<details>
<summary>dynamic programming language</summary>

memory allocation for primitive data types happens at runtime not at compile time
</details>

---
<details>
<summary>dynamic loading</summary>

1. when use import statement
2. compiler checks whether import packages present or not if not will throw package does not exist error
3. package will not load into memory at compile time
4. at runtime, when jvm encounters any class/interface from specified package then only that required class/interface will load into memory
5. above loading classes at runtime when encounter is called dynamic loading

</details>

---

<details>

<summary>7 oops principles</summary>

1. Class
2. Object
3. Encapsulation
4. Abstraction
5. Inheritance
6. Polymorphism
7. Message Passing


</details>

---
<details>
<summary>1. Class</summary>

</details>

---
<details>
<summary>1. Class</summary>

</details>

---
<details>
<summary>2. Object</summary>

</details>

---
<details>
<summary>3. Encapsulation</summary>

</details>

---
<details>
<summary>4. Abstraction</summary>

</details>

---
<details>
<summary>5. Inheritance</summary>

- code reusability
- parent child relation( **_extends_** (class to class/ interface to interface), **_implements_** (class to interface))
- multiple inheritance ( does not support)
</details>

---
<details>
<summary>6. Polymorphism</summary>

- many forms
- **_Flexibility_**
- two types
  - **static polymorphism** : compilation time (overloading)
    - two types
      - method overloading
      - operator overloading (+ used by adding and concatenation): not possible
  - **dynamic polymorphism**: Runtime (over-riding)
</details>

---
<details>
<summary>7. Message Passing</summary>
</details>

---
<details>
<summary>Garbage Collector</summary>

- responsible for destroying objects

</details>

---

<details>
<summary>Parameter passing</summary>

- call by value : if we pass value to parameter
- call by reference: if we pass memory location as parameter
- java supports call by value
```text

1.int i =9;
2.callMethod(i); // value is passed not address
3.sout(i); // i will be 9 always even if i value changes inside callMethod

1.ArrayList<Integer> al = new ArrayList<>(Arrays.asList(1,2,3,4,5));
2.callListMethod(al); // call by value but behaves like call by refrence
3.sout(al); // list data depends on callListMethod if it alters in that method 

Why in Classes it differs?
because in java call by value 
- for primitive data type : new value is passed as parameter
- for class(non-primitive): new value is passed as parameter but that value is reference id
                            Hashcode value of object



```

```java

import java.util.*;
class Main {
    public static void main(String[] args) {
       List<Integer> al = new ArrayList<>(Arrays.asList(1,2,3,4,5));
       int i=0;
       changePrimitive(i); // updating i to 6
       System.out.println(i); // printing 0 pass by calue
       
       changeALData(al);// adding new value 6
       System.out.println(al);//[1, 2, 3, 4, 5, 6] 
       
       //input [1, 2, 3, 4, 5, 6] 
       changeALReference(al);// creating new ref and adding 7
       System.out.println(al);// getting old ref data not new
       //output [1, 2, 3, 4, 5, 6]
    }
    
    static void changePrimitive(int i){
        i = 5;
    }
    
    static void changeALData(List<Integer> al){
        al.add(6);
    }
    static void changeALReference(List<Integer> al){
        al = new ArrayList<>(al);
        al.add(7);
    }
}
```
</details>

---

<details>
<summary>Unicode and Internationalization</summary>

- ASCII: 1 byte(8 bits)  (english characters and numerics and some symbols)
- Unicode: 2 byte character representation (includes English, Hindi , Chinese etc.)
- Internationalization: supporting multiple languages in application (input and output both)


```text
Locale : Language + Country (Region)
Locale locale = new Locale("en","US"); // english language and US region
Locale locale = new Locale("hi","IN"); // hindi language and INDIA region
Locale locale = new Locale("en","IN"); // english language and INDIA region


Locale does NOT translate automatically
👉 It just tells Java which format/language to use


  
 
```
```text
Messages in Spring Boot
  messages_en.properties --> greeting=Hello
  messages_hi.properties --> greeting=नमस्ते
```

```java
import java.util.Locale;
import java.util.ResourceBundle;

public class MessageExample {
    public static void main(String[] args) {

        Locale english = new Locale("en", "US");
        Locale hindi = new Locale("hi", "IN");

        ResourceBundle enBundle = ResourceBundle.getBundle("messages", english);
        ResourceBundle hiBundle = ResourceBundle.getBundle("messages", hindi);

        System.out.println("English: " + enBundle.getString("greeting"));
        System.out.println("Hindi: " + hiBundle.getString("greeting"));
    }
}
```

```text
spring.messages.basename=messages
-----------------------------------------------------------------
import org.springframework.context.MessageSource;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Locale;

@RestController
public class HelloController {

    private final MessageSource messageSource;

    public HelloController(MessageSource messageSource) {
        this.messageSource = messageSource;
    }

    @GetMapping("/hello")
    public String hello(Locale locale) {
        return messageSource.getMessage("greeting", null, locale);
    }
}
```
</details>

---

<details>
<summary>Type casting</summary>

<details>
<summary>Primitive data Types Type Casting </summary>  

- widening (implicit) : byte (1)-> short(2) -> int(4) -> long(8) -> float(4) -> double(8)
- narrowing (explicit) : double -> float -> long -> int -> short -> byte

</details>

<details>
<summary>implicit type casting</summary>
- happens automatically by compiler
- only widening is possible
- no data loss

```java
int i = 10;
long l = i; // implicit widening from int to long
``` 
</details>

<details>
<summary>explicit type casting</summary>

- done manually by programmer
- narrowing is possible
- data loss possible

```java
double d = 9.99;
int i = (int) d; // explicit narrowing from double to int, i will be 9, decimal part lost
``` 

```java
int i = 1000;
byte b = (byte) i; // explicit narrowing from int to byte, b will be -24, data loss due to overflow 

```

- only lower bits are retained in narrowing, if value exceeds range then it wraps around
- In Implicit type casting, conversions are not possible between char and byte, short
  and char, but, in explicit type casting conversions are possible in between char and byte,
  char and short, why because, explicit type casting is forcable  type casting.

</details>

<details>
<summary>reference type casting</summary> 

- upcasting (implicit) : child to parent
- downcasting (explicit) : parent to child

```java
class Animal {}
class Dog extends Animal {}   
```

```java
Dog dog = new Dog();
Animal animal = dog; // implicit upcasting from Dog to Animal
```
```java
Animal animal = new Dog();
Dog dog = (Dog) animal; // explicit downcasting from Animal to Dog, safe because actual object is Dog
``` 

- Can you upcast an object and then downcast it back safely?
  (e.g., Dog dog = new Dog(); Animal animal = dog; Dog back = (Dog) animal; – Yes, if the original object is of the target type.)
- How does casting affect method overriding in polymorphism?
  (Casting doesn't change the actual method called; it's based on the runtime object type, not the reference type.)
</details>

</details>


---


<details>
<summary></summary>

</details>

---

<details>
<summary></summary>

</details>

---

