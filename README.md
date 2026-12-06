# olympiad-cpp

**RU** | [EN](#english)

Код на C++ для олимпиадной группы (7–9 классы): решения задач наших контестов на Codeforces и примеры с уроков.

## Структура

```
contests/
  YYYY-MM-DD-<название>/        # один контест
    <буква>-<задача>/           # одна задача
      solution.cpp              # полное решение
      solution_subtaskN.cpp     # (по желанию) решения под подзадачи
      README.md                 # (по желанию) идея и разбор
lessons/
  NN-<тема>/                    # код и примеры с урока по теме
templates/
  template.cpp                  # шаблон для начала решения
```

Пример: `contests/2026-12-05-weekly-primes/C-divisor-count/solution.cpp`.

## Как запускать

```bash
g++ -O2 -std=c++17 -o solution solution.cpp
./solution < input.txt
```

## Правила

- Сначала попробуйте решить задачу сами, потом смотрите решение.
- Решения появляются после окончания контеста.
- Условия задач на Codeforces, здесь только код и разборы.

---

<a id="english"></a>
## English

C++ code for an olympiad programming group (grades 7–9): solutions to our Codeforces contest problems and code from lessons.

### Layout

```
contests/
  YYYY-MM-DD-<name>/            # one contest
    <letter>-<problem>/         # one problem
      solution.cpp              # full solution
      solution_subtaskN.cpp     # (optional) subtask solutions
      README.md                 # (optional) idea and editorial
lessons/
  NN-<topic>/                   # code and examples from a lesson
templates/
  template.cpp                  # starter template
```

Example: `contests/2026-12-05-weekly-primes/C-divisor-count/solution.cpp`.

### How to run

```bash
g++ -O2 -std=c++17 -o solution solution.cpp
./solution < input.txt
```

### Rules

- Try the problem yourself first, then read the solution.
- Solutions are published after the contest ends.
- Statements live on Codeforces; this repo holds code and editorials only.
