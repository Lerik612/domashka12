# Домашнее задание к работе 12

## 1. Условие задачи

Вариант 1. Вычислить размер основных типов данных в байтах. Не использовать `sizeof` и константы из `limits.h` и `float.h`.

## 2. Алгоритм
1. Начало
2. Создать массивы по 2 элемента для всех нужных типов (char, short, int, float, double и т.д.).
3. Взять адреса первого и второго элемента каждого массива.
4. Привести к char* (чтобы считать в байтах).
5. Вычесть из второго адреса первый — это и есть размер в байтах.
6. Вывести название типа и результат.
7. Конец
## 3. Блок-схема и код
![Блок-схема работы 12](https://raw.githubusercontent.com/Lerik612/domashka12/795c90e3566e2b40ce2a9adff9f1bbe92a7e8c93/blok-shema12.svg)

```c
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <stdlib.h>
#include <locale.h>

int main() {
    setlocale(LC_ALL, ".UTF-8");
    // Объявляем массивы по 2 элемента для каждого типа данных
    char arr_c[2];
    short arr_s[2];
    int arr_i[2];
    long arr_l[2];
    float arr_f[2];
    double arr_d[2];

    // Приведение к (char*) нужно, чтобы разница считалась в байтах (1 шаг = 1 байт)
    int size_c = (char*)&arr_c[1] - (char*)&arr_c[0];
    int size_s = (char*)&arr_s[1] - (char*)&arr_s[0];
    int size_i = (char*)&arr_i[1] - (char*)&arr_i[0];
    int size_l = (char*)&arr_l[1] - (char*)&arr_l[0];
    int size_f = (char*)&arr_f[1] - (char*)&arr_f[0];
    int size_d = (char*)&arr_d[1] - (char*)&arr_d[0];

    // Выводим результат
    printf("char: %d байт\n", size_c);
    printf("short: %d байт\n", size_s);
    printf("int: %d байт\n", size_i);
    printf("long: %d байт\n", size_l);
    printf("float: %d байт\n", size_f);
    printf("double: %d байт\n", size_d);

    return 0;
}
```
## 4. Информация о разработчике:

Баженова Валерия Андреевна 6ТИИ-261 1 ПОДГРУППА
