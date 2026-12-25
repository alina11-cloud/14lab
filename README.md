# Домашняя работа 14
# Вариант 27
# Условие 
### Вычислить сумму или произведение элементов массива, расположенных между минимальным и максимальным элементами. Выбор операции задаётся параметром int type.


![](14.png)

# Код
```c
int begin = min_index;
int end = max_index;
if (begin > end) {
    int temp = begin;
    begin = end;
    end = temp;
}

if (end - begin <= 1) {
    return NAN;
}

double result = (type == 1) ? 0 : 1;
for (int i = begin + 1; i < end; i++) {
    if (type == 1)
        result += ptr_array[i];
    else
        result *= ptr_array[i];
}
return result;
```
