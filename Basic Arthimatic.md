# Java – Character Arithmetic & Type Conversion

## 1. Character Arithmetic

- Java automatically promotes `char` to `int` during arithmetic operations.
- A `char` stores a numeric Unicode value.

Examples:

```java
'a' + '1'       // 146 (97 + 49)
'a' + 1         // 98
'2' + '3'       // 101 (50 + 51), NOT 5
int abc = 'c';  // 99
```

**Important:** Java converts `char` to `int` during arithmetic. It does NOT automatically interpret digit characters as their numeric values.

### Convert digit char to integer

```java
int num = '5' - '0';  // 5
int num = '9' - '0';  // 9
```

Reason: `'5'` = 53 and `'0'` = 48. Therefore, 53 - 48 = 5.

### Convert integer to char

```java
int num = 98;
char ch = (char) num;  // 'b'
```

### Character shifting

```java
char ch = (char)('a' + 3);  // 'd'
```

---

## 2. Integer.parseInt() vs Integer.valueOf()

| Method | Return type |
|---|---|
| Integer.parseInt("123") | primitive int |
| Integer.valueOf("123") | Integer object |

```java
int a = Integer.parseInt("123");
Integer b = Integer.valueOf("123");
```

### Autoboxing
Primitive → Wrapper object

```java
int a = 10;
Integer b = a;
```

### Unboxing
Wrapper object → Primitive

```java
Integer a = 10;
int b = a;
```

---

## 3. Integer Caching

Java caches Integer objects for values from -128 to 127 by default.

```java
Integer a = Integer.valueOf(100);
Integer b = Integer.valueOf(100);

System.out.println(a == b);  // true
```

For values outside the default cache range, separate objects are generally returned.

```java
Integer a = Integer.valueOf(200);
Integer b = Integer.valueOf(200);

System.out.println(a == b);  // typically false
```

**Interview tip:** Use `.equals()` to compare Integer values, not `==`.

---

## 4. Important Type Conversions

| Conversion | Syntax |
|---|---|
| int → char | `(char) num` |
| char → int | `int num = ch` |
| digit char → int | `ch - '0'` |
| String → int | `Integer.parseInt(s)` |
| String → Integer | `Integer.valueOf(s)` |
| int → String | `String.valueOf(num)` |
| char → String | `String.valueOf(ch)` |
| String → char | `s.charAt(0)` |

---

## 5. String Concatenation vs Arithmetic

```java
System.out.println(10 + 20);       // 30
System.out.println("10" + "20");   // 1020
System.out.println("10" + 20);     // 1020
System.out.println('5' + 2);       // 55
```

Remember:
- `+` between numeric values performs addition.
- If either operand is a String, `+` performs concatenation.
- `char` participates in numeric arithmetic unless String concatenation applies.
