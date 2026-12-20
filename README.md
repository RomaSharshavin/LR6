# Лабораторная работа №6

## 1. Порядок выполнения работы

### 1.1. Создание аккаунта на GitHub
На момент выполнения работы аккаунт на GitHub уже был создан.

![Рисунок 1 – Имеющийся аккаунт на GitHub](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA1.png)

*Рисунок 1 – Имеющийся аккаунт на GitHub*

### 1.2. Сделать Fork репозитория

![Рисунок 2 – Настройки Fork](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA2.png)

*Рисунок 2 – Настройки Fork*

![Рисунок 3 – Готовая копия репозитория на аккаунте](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA3.png)

*Рисунок 3 – Готовая копия репозитория на аккаунте*

### 1.3. Установить Git

![Рисунок 4 – Проверка, установлен ли Git](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA4.png)

*Рисунок 4 – Проверка, установлен ли Git*

### 1.4. Настроить клиент Git
Так как аккаунт уже использовался, устанавливать почту не требуется, так как она корректна.

![Рисунок 5 – Настройка клиента Git](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA5.png)

*Рисунок 5 – Настройка клиента Git*

### 1.5. Клонировать личный репозиторий

![Рисунок 6 – Клонирование репозитория через терминал](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA6.png)

*Рисунок 6 – Клонирование репозитория через терминал*

![Рисунок 7 – Клон репозитория в проводнике](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA7.png)

*Рисунок 7 – Клон репозитория в проводнике*

### 1.6. Добавить файл через интерфейс GitHub и подтянуть изменения
В правом верхнем углу репозитория нажал **Add file → Create new file**, ввёл имя файла и описание, после чего применил изменения. Результат представлен на рисунке 8.

![Рисунок 8 – Добавленный файл в репозиторий](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA8.png)

*Рисунок 8 – Добавленный файл в репозиторий*

Чтобы подтянуть файлы из удалённого репозитория в локальный, использовал команду `git pull origin master`.

![Рисунок 9 – Вытягивание изменений](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA9.png)

*Рисунок 9 – Вытягивание изменений*

## 2. Локальное продолжение работы

### 2.1. Получить историю операций для каждой из веток
Для вывода информации по всем веткам использовалась команда `git log --oneline --graph --all`. Чтобы посмотреть список доступных веток, использовал команду `git branch -a`.

![Рисунок 10 – Список всех веток и история операций всех веток в виде графа](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA10.png)

*Рисунок 10 – Список всех веток и история операций всех веток в виде графа*

### 2.2. Просмотреть последние изменения
Команда: `git show`

![Рисунок 11 – Просмотр изменений последнего коммита](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA11.png)

*Рисунок 11 – Просмотр изменений последнего коммита*

### 2.3. Выполнить слияние в ветку master, разрешив конфликт

![Рисунок 12 – Изменение файла для мержа](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA12.png)

*Рисунок 12 – Изменение файла для мержа*

![Рисунок 13 – Мерж веток](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA13.png)

*Рисунок 13 – Мерж веток*

### 2.4. Удалить побочную ветку после слияния
Команда: `git branch -d origin/branch1`

### 2.5. Сделать изменения и зафиксировать их несколько раз

![Рисунок 14 – Добавленные 2 коммита с изменением readme](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA14.png)

*Рисунок 14 – Добавленные 2 коммита с изменением readme*

### 2.6. Сделать откат коммита
Команды:

```bash
git reset --hard 86253ede3e8d7dbf7b76a14e7f286ced03788ce7
git push -f
```

![Рисунок 15 – Результат после отката](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA15.png)

*Рисунок 15 – Результат после отката*

### 2.7. Создать ветку для отчёта
Ветка `report` создана через интерфейс GitHub.

![Рисунок 16 – Создание ветки с отчетом через интерфейс](https://raw.githubusercontent.com/RomaSharshavin/LR6/report/screenshots/%D0%A0%D0%B8%D1%81%D1%83%D0%BD%D0%BE%D0%BA16.png)

*Рисунок 16 – Создание ветки с отчетом через интерфейс*

---

## 3. История операций и финальная фиксация

### 3.1. Получить историю операций в форматированном виде
Для получения истории операций в формате «сокращённый хэш + дата + имя автора + комментарий» использовалась команда:

```bash
git log --pretty=format:"%h | %ad | %an | %s" --date=short
```

Пример вывода:

```
8ab05a9 | 2026-12-21 | Группа 4517 Шаршавин Р.А. | Добавлена папка с скриншатми для первых 13 заданий
86253ed | 2026-12-21 | Группа 4517 Шаршавин Р.А. | Изменение файла для слияния
56f732a | 2026-12-21 | RomaSharshavin | Тестовое добавление файла через интерфейс
921f53b | 2020-11-21 | Kurtyanik | Обновление информации
0f9f50d | 2020-11-21 | Kurtyanik | Заполнил файл
c08a654 | 2020-11-21 | Kurtyanik | Файл создан пустым
3c6e913 | 2020-11-21 | Kurtyanik | Initial commit
...
```

### 3.2. Финальная фиксация изменений
После добавления отчёта выполнена финальная фиксация:

```bash
git add README.md
git commit -m "Оформлен отчёт по лабораторной работе №6"
```

### 3.3. Отправка локальных изменений в GitHub
Синхронизация с удалённым хранилищем:

```bash
git push origin report
```
