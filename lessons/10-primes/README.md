# 10. Простые числа / Prime numbers

**RU.** Код с урока в субботу 5 декабря. В каждом файле подробные комментарии: что делает каждая часть кода.

| Файл | Что делает | Сложность |
|---|---|---|
| `1_is_prime.cpp` | Проверяет, простое ли число: перебор делителей до √n | O(√n) |
| `2_sieve.cpp` | Решето Эратосфена: все простые числа от 2 до n | O(n log log n) |
| `3_factorization.cpp` | Раскладывает число на простые множители | O(√n) |

Главные идеи:
1. Если у n есть делитель, то есть делитель не больше √n. Поэтому цикл идёт, пока `d * d <= n`.
2. В решете вычёркиваем кратные каждого простого i, начиная с `i * i`.
3. При разложении делим n на d, пока делится (`while`), а в конце остаток `n > 1` тоже простой множитель.
4. Для больших n используйте `long long`.

**EN.** Code from the Saturday, 5 December lesson. Each file is commented step by step (comments are in Russian).

| File | What it does | Complexity |
|---|---|---|
| `1_is_prime.cpp` | Primality test by trial division up to √n | O(√n) |
| `2_sieve.cpp` | Sieve of Eratosthenes: all primes from 2 to n | O(n log log n) |
| `3_factorization.cpp` | Prime factorization | O(√n) |

Run / Запуск:

```bash
g++ -O2 -std=c++17 -o prog 1_is_prime.cpp
echo 97 | ./prog
```
