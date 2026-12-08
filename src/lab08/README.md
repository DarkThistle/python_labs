# ЛР8 – Модель данных без классов: запись Student как словарь, валидация и сериализация

---

## Модуль src/lab08/models.py

---

### Функция **make_student(fio, birthdate, group, gpa) -> dict**

Проверяет, что ФИО и группа являются непустыми строками (ФИО содержит как минимум фамилию и имя), дата рождения соответствует формату ISO 8601 (YYYY-MM-DD), реально существует (отсеиваются некорректные дни через date.fromisoformat) и не находится в будущем, а gpa является числом в диапазоне от 0.0 до 5.0 (целые числа приводятся к float). Возвращает готовый словарь.

```python
def make_student(fio, birthdate, group, gpa):
    if not isinstance(fio, str) or not fio.strip():
        raise ValueError('Некорректное ФИО')
    if not isinstance(group, str) or not group.strip():
        raise ValueError('Некорректная группа')
    if not isinstance(birthdate, str):
        raise ValueError('Дата должна быть строкой')
    try:
        birth = date.fromisoformat(birthdate)
    except ValueError:
        raise ValueError('Некорректная дата рождения')
    if birth.isoformat() != birthdate or birth > date.today():
        raise ValueError('Дата рождения указана неверно')
    if isinstance(gpa, bool) or not isinstance(gpa, (int, float)):
        raise ValueError('GPA должен быть числом')
    if not 0 <= gpa <= 5:
        raise ValueError('GPA должен быть от 0 до 5')

    return {'fio': fio.strip(), 'birthdate': birthdate, 'group': group.strip(), 'gpa': float(gpa)}
```

---

### Функция **validate_student(rec: dict) -> None**

Убеждается, что набор ключей в точности равен STUDENT_FIELDS (нет пропущенных или лишних полей), после чего повторно прогоняет значения через логику конструктора. При нарушении поднимает ValueError.

```python
def validate_student(rec):
    if not isinstance(rec, dict) or set(rec) != set(STUDENT_FIELDS):
        raise ValueError('Неверный набор полей студента')

    make_student(rec['fio'], rec['birthdate'], rec['group'], rec['gpa'])
```

---

### Функция **student_age(rec: dict, today=None) -> int**

Эта функция перебирает пары, сумма элементов которых должна быть равна target

```python
def student_age(rec, today=None):
    validate_student(rec)
    birth = date.fromisoformat(rec['birthdate'])
    if today is None:
        today = date.today()
    age = today.year - birth.year
    if (today.month, today.day) < (birth.month, birth.day):
        age -= 1

    return age
```

---

### Функция **format_student(rec: dict) -> str**

Более быстрая версия прошлой функции, но она делает это за один проход, используя словарь.

```python
def format_student(rec):
    validate_student(rec)
    fio = rec['fio'].split()
    initials = ''.join(part[0] + '.' for part in fio[1:])

    return (f'{fio[0]} {initials} ({rec["group"]}), {student_age(rec)} лет, GPA {rec["gpa"]:.2f}')
```

![test3](/images/lab07/search.png)

---

### Функция **student_to_dict(rec: dict) -> dict**

Более быстрая версия прошлой функции, но она делает это за один проход, используя словарь.

```python
def student_to_dict(rec):
    validate_student(rec)

    return {key: rec[key] for key in STUDENT_FIELDS}
```

---

### Функция **student_from_dict(d: dict) -> dict**

Более быстрая версия прошлой функции, но она делает это за один проход, используя словарь.

```python
def student_from_dict(d):
    try:
        return make_student(d['fio'], d['birthdate'], d['group'], d['gpa'])
    except (KeyError, TypeError) as error:
        raise ValueError(f'Некорректная запись студента: {error}')
```

---

## src/lab08/serialize.py

---

### Функция **students_to_json(list[dict], path)**

пузырёк — проходим по списку, меняем соседей местами, если они стоят не по порядку; за проход максимум «всплывает» в конец

```python
def students_to_json(students, path):
    data = [student_to_dict(student) for student in students]
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    with open(path, 'w', encoding='utf-8') as file:
        json.dump(data, file, ensure_ascii=False, indent=2)
```

---

### Функция **students_from_json(path) -> list[dict]**

вставками — берём очередной элемент и сдвигаем его влево, пока он не встанет на место; на почти отсортированных данных почти линейна — и именно поэтому её кусок живёт внутри sorted

```python
def students_from_json(path):
    with open(path, encoding='utf-8') as file:
        data = json.load(file)
    students = []
    for i, item in enumerate(data, start=1):
        try:
            students.append(student_from_dict(item))
        except (ValueError, TypeError) as error:
            raise ValueError(f'record {i}: {error}') from error

    return students
```
