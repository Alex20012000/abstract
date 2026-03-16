# Основные типы данных и операторы в C++

## 1. Целочисленные типы

### Основные целые типы
```cpp
int         // целое число (4 байта)
short       // короткое целое (2 байта)
long        // длинное целое (4-8 байт)
long long   // очень длинное целое (8 байт)
````

### Беззнаковые версии

```cpp
unsigned int        // только неотрицательные числа
unsigned short      // 0 до 65535
unsigned long       // 0 до 4,294,967,295
unsigned long long  // 0 до 18,446,744,073,709,551,615
```

### Примеры

```cpp
int a = 10;
int b = -5;
unsigned int c = 100;  // нельзя отрицательные
short d = 32000;
long e = 1000000;
```

---

## 2. Символьный тип

```cpp
char  // символ или малое целое (1 байт)
```

### Примеры

```cpp
char ch = 'A';
char digit = '5';
char code = 65;      // то же что 'A'
char newline = '\n'; // escape-последовательность
char backslash = '\\';
```

---

## 3. Логический тип

```cpp
bool  // true (истина) или false (ложь)
```

### Примеры

```cpp
bool flag = true;
bool isReady = false;
bool result = (5 > 3);  // true
```

---

## 4. Вещественные типы

```cpp
float       // 4 байта (7 знаков)
double      // 8 байт (15-16 знаков)
```

### Примеры

```cpp
float f = 3.14f;        // суффикс f для float
double d = 3.14159;
double scientific = 1.5e-10;  // 1.5 * 10^-10
double inf = 1.0 / 0.0;  // бесконечность
double nan = 0.0 / 0.0;  // NaN (не число)
```
