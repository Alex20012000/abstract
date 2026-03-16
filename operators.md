
# Операторы в C++

## 5. Арифметические операторы

### Бинарные операторы

```cpp
+   // сложение
-   // вычитание
*   // умножение
/   // деление
%   // остаток от деления (только для целых)
````

### Примеры

```cpp
int a = 10, b = 3;

int sum = a + b;        // 13
int diff = a - b;       // 7
int prod = a * b;       // 30
int quot = a / b;       // 3 (целочисленное деление!)
int rem = a % b;        // 1 (остаток)

double x = 10.0, y = 3.0;
double div = x / y;     // 3.33333 (вещественное деление)
```

### Унарные операторы

```cpp
+   // унарный плюс (редко используется)
-   // унарный минус (смена знака)
++  // инкремент (увеличение на 1)
--  // декремент (уменьшение на 1)
```

### Префиксный и постфиксный инкремент/декремент

```cpp
int i = 5;

// Префиксный — сначала изменяет, потом использует
int a = ++i;    // i = 6, a = 6

// Постфиксный — сначала использует, потом изменяет
int b = i++;    // i = 7, b = 6 (использовал старое значение!)
```

---

# 6. Операторы сравнения

```cpp
==  // равно
!=  // не равно
<   // меньше
>   // больше
<=  // меньше или равно
>=  // больше или равно
```

### Примеры

```cpp
int x = 5, y = 10;

bool res1 = (x == y);   // false
bool res2 = (x != y);   // true
bool res3 = (x < y);    // true
bool res4 = (x > y);    // false
bool res5 = (x <= 5);   // true
bool res6 = (y >= 10);  // true
```

---

# 7. Логические операторы

```cpp
&&  // логическое И (AND) — true, если оба true
||  // логическое ИЛИ (OR) — true, если хотя бы один true
!   // логическое НЕ (NOT) — инвертирует значение
```

### Таблица истинности

```cpp
true && true   = true
true && false  = false
false && true  = false
false && false = false

true || true   = true
true || false  = true
false || true  = true
false || false = false

!true  = false
!false = true
```

### Примеры

```cpp
bool a = true, b = false;

bool and_res = a && b;      // false
bool or_res = a || b;       // true
bool not_res = !a;          // false

// Сложные условия
int age = 25;
bool hasLicense = true;

bool canDrive = (age >= 18) && hasLicense;  // true

int temp = 30;
bool isComfortable = (temp > 20) && (temp < 25);  // false
bool isExtreme = (temp <= 0) || (temp >= 35);     // false
```

### Ленивые вычисления

```cpp
// Второй операнд не вычисляется, если результат уже известен

bool res = (5 > 10) && (expensive_function());  
// expensive_function не вызовется

bool res2 = (5 < 10) || (expensive_function()); 
// expensive_function не вызовется
```

---

# 8. Поразрядные операторы

```cpp
&   // побитовое И (AND)
|   // побитовое ИЛИ (OR)
^   // побитовое исключающее ИЛИ (XOR)
~   // побитовое НЕ (NOT)
<<  // сдвиг влево
>>  // сдвиг вправо
```

### Примеры

```cpp
unsigned char a = 0b0011;  // 3 в двоичной
unsigned char b = 0b0101;  // 5 в двоичной

unsigned char and_bits = a & b;   // 0b0001 (1)
unsigned char or_bits = a | b;    // 0b0111 (7)
unsigned char xor_bits = a ^ b;   // 0b0110 (6)

unsigned char not_a = ~a;         // инверсия всех битов

unsigned char left_shift = a << 1;  // 0b0110 (6) умножение на 2
unsigned char right_shift = a >> 1; // 0b0001 (1) деление на 2
```

---

# 9. Операторы присваивания

### Простое присваивание

```cpp
int x = 10;
```

### Составные операторы

```cpp
x += 5;    // x = x + 5
x -= 3;    // x = x - 3
x *= 2;    // x = x * 2
x /= 4;    // x = x / 4
x %= 3;    // x = x % 3

x &= 1;    // x = x & 1
x |= 2;    // x = x | 2
x ^= 3;    // x = x ^ 3

x <<= 2;   // x = x << 2
x >>= 1;   // x = x >> 1
```

---

# 10. Операторы работы с памятью

```cpp
&   // взятие адреса
*   // разыменование указателя
[]  // индексация массива
.   // доступ к члену структуры/класса
->  // доступ через указатель
```

### Примеры

```cpp
int x = 5;

int* ptr = &x;      // взятие адреса
int y = *ptr;       // разыменование

int arr[3] = {1, 2, 3};
int first = arr[0]; // индексация

struct Point { int x; int y; } p;

p.x = 10;           // доступ через точку

Point* pptr = &p;
pptr->y = 20;       // доступ через стрелку
```

---

# 11. Тернарный оператор

```cpp
условие ? выражение1 : выражение2
```

### Примеры

```cpp
int age = 20;

string status = (age >= 18) 
    ? "Взрослый"
    : "Ребенок";

int x = 5, y = 10;
int max = (x > y) ? x : y;  // 10

// Вложенный тернарный оператор (лучше избегать)
int res = (a > b) 
    ? ((a > c) ? a : c) 
    : ((b > c) ? b : c);
```

---

# 12. Операторы преобразования типов

```cpp
static_cast<тип>(выражение)
(тип)выражение
```

### Примеры

```cpp
double pi = 3.14159;

int intPi = static_cast<int>(pi);  // 3

int a = 5, b = 2;

double div = static_cast<double>(a) / b;  // 2.5
```

