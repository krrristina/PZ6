# Практическая работа № 6
## Тема: "Использование ORM (GORM). Модели, миграции и связи между таблицами."
## Подготовила: Сорокина К.С., ЭФМО-01-25.
### Выполнены следующие цели:
- Понять, что такое ORM и чем удобен GORM.
- Научиться описывать модели Go-структурами и автоматически создавать таблицы (миграции через AutoMigrate).
- Освоить базовые связи: 1:N и M:N + выборки с Preload.
- Написать короткий REST (2–3 ручки) для проверки результата.


### Версия psql: 
psql (PostgreSQL) 17.6

#### Создание БД:
```bash
CREATE DATABASE pz6_gorm;
```
#### Структура проекта:
```bash
pz6-gorm/
  cmd/server/main.go
  internal/db/postgres.go
  internal/models/models.go
  internal/http/router.go
  internal/http/handlers.go
  go.mod
```
## Запросы через Postman:
### Проверка health:
![health](https://github.com/krrristina/PZ6/blob/4001e56c054841724017845feae057418ae0d580/screenshots/%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0%20health.png)

### Создание пользователя:
![user](https://github.com/krrristina/PZ6/blob/4001e56c054841724017845feae057418ae0d580/screenshots/%D1%81%D1%80%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5%20%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F.png)

### Создание заметки:
![note](https://github.com/krrristina/PZ6/blob/4001e56c054841724017845feae057418ae0d580/screenshots/%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5%20%D0%B7%D0%B0%D0%BC%D0%B5%D1%82%D0%BA%D0%B8.png)

### Проверка:
![curl](https://github.com/krrristina/PZ6/blob/4001e56c054841724017845feae057418ae0d580/screenshots/%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0%202.png)

## Подключение к БД
### Фрагмент схемы БД:
![bd](https://github.com/krrristina/PZ6/blob/4001e56c054841724017845feae057418ae0d580/screenshots/%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0%20%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80.png)

### Запрос 1:
![select1](https://github.com/krrristina/PZ6/blob/4001e56c054841724017845feae057418ae0d580/screenshots/%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0%20%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BE%D1%81%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%BD%D0%BE%D1%81%D1%82%D0%B8.png)

### Запрос 2:
![select2](https://github.com/krrristina/PZ6/blob/4001e56c054841724017845feae057418ae0d580/screenshots/%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BE%D1%81%D0%BF%D0%BE%D1%81%D0%BE%D0%B1%D0%BD%D0%BE%D1%81%D1%82%D1%8C%202.png)

## Краткое описание ORM и GORM
ORM (Object-Relational Mapping) — это технология, которая переводит объекты и структуры вашего кода в таблицы базы данных и обратно. Вместо написания сложных SQL-запросов вручную, разработчик работает с привычными объектами и методами на языке программирования.
GORM — самая популярная ORM-библиотека для Go. Она значительно ускорила разработку проекта, позволив автоматически создавать таблицы через AutoMigrate, без ручного написания SQL. GORM обеспечивает безопасность от SQL-инъекций благодаря параметризованным запросам, а также упростил работу со связями между таблицами (1:N и M:N). Функция Preload позволила загружать связанные данные одной строкой кода вместо написания сложных JOIN-запросов. В итоге код стал компактнее, безопаснее и быстрее в разработке.

## Ошибки и их решение:
| Ошибка                                 | Решение                                                         |
| -------------------------------------- | --------------------------------------------------------------- |
| DB_DSN is empty                        | Установлена переменнуая окружения DB_DSN                          |
| connect db: error connecting to server | Проверка, запущен ли PostgreSQL, и правильности учетных данных|
| duplicate key value violates unique    | Email уже существует в базе — использовать другой email          |
| relation "users" does not exist        | Таблица не создана — убедиться, что AutoMigrate выполнился      |
| user not found                         | При создании заметки указан несуществующий userId               |


## Контрольные вопросы и ответы по GORM

## 1. Что такое ORM и зачем она нужна, если есть database/sql? Приведите 2–3 плюса и 1–2 минуса.

### Определение
**ORM (Object-Relational Mapping)** — это технология, которая автоматически преобразует объекты программного кода (структуры Go) в записи реляционной базы данных и наоборот. ORM действует как "переводчик" между объектным миром приложения и реляционным миром БД.

### Плюсы ORM (по сравнению с database/sql):

1. **Скорость разработки** — не нужно писать вручную SQL-запросы для типовых операций (CRUD). Код более компактный и читаемый:
   ```go
   // С ORM (GORM)
   db.Create(&user)
   
   // С database/sql
   query := "INSERT INTO users (name, email) VALUES ($1, $2)"
   _, err := db.Exec(query, user.Name, user.Email)
   ```

2. **Безопасность** — ORM автоматически использует параметризованные запросы, защищая от SQL-инъекций. Параметры передаются отдельно, а не подставляются в строку.

3. **Поддержка миграций** — можно создавать и обновлять схему БД прямо из кода через `AutoMigrate`, без написания отдельных SQL-файлов.

4. **Кроссплатформенность** — один и тот же код GORM работает с PostgreSQL, MySQL, SQLite и другими БД без изменений.

### Минусы ORM:

1. **Производительность** — сгенерированные ORM-запросы могут быть неоптимальными. Для больших объёмов данных или сложных запросов ручной SQL часто работает быстрее.

2. **Ограничения для сложных операций** — ORM хорошо работает с простыми CRUD-операциями, но для сложной аналитики, оконных функций, агрегаций часто приходится писать сырой SQL через `Raw()` или `Exec()`.

---

## 2. Как в GORM описать связи 1:N и M:N? Какие теги на полях вы использовали?

### Связь 1:N (One-to-Many)

**Пример:** Один пользователь может иметь много заметок.

```go
type User struct {
    ID    uint
    Name  string
    Notes []Note  // слайс связанных заметок (1:N)
}

type Note struct {
    ID     uint
    Title  string
    UserID uint    // внешний ключ (Foreign Key)
    User   User    // обратная ссылка на пользователя
}
```

**Объяснение:**
- В модели `User` поле `Notes` — это слайс заметок, GORM автоматически создаст связь
- В модели `Note` поле `UserID` — это внешний ключ, указывающий на User
- GORM автоматически определяет связь по имени поля: `UserID` → внешний ключ для таблицы users

---

### Связь M:N (Many-to-Many)

**Пример:** Заметка может иметь много тегов, а тег может быть в много заметках.

```go
type Note struct {
    ID    uint
    Title string
    Tags  []Tag `gorm:"many2many:note_tags;"`  // M:N с указанием промежуточной таблицы
}

type Tag struct {
    ID    uint
    Name  string
    Notes []Note `gorm:"many2many:note_tags;"`  // обратная ссылка
}
```

**Объяснение:**
- Тег `gorm:"many2many:note_tags;"` указывает, что это связь многие-ко-многим
- `note_tags` — название промежуточной таблицы, которую создаст GORM
- Обе модели должны иметь этот тег с одним и тем же названием таблицы
- Промежуточная таблица будет содержать два внешних ключа: `note_id` и `tag_id`

---

## 3. Что делает AutoMigrate? В каких случаях его недостаточно?

### Что делает AutoMigrate?

`AutoMigrate` — это функция GORM, которая автоматически создаёт или обновляет таблицы БД в соответствии с определением структур Go.

```go
db.AutoMigrate(&User{}, &Note{}, &Tag{})
```

**Что он делает:**
- Создаёт таблицы, если их нет
- Добавляет новые поля в существующие таблицы
- Создаёт индексы на основе тегов `gorm:"index"` и `gorm:"uniqueIndex"`
- Создаёт внешние ключи для связей (1:N, M:N)
- Создаёт промежуточные таблицы для M:N связей

### Когда AutoMigrate недостаточно?

1. **Удаление полей** — `AutoMigrate` не удаляет старые поля, которые больше не нужны. Нужно удалять вручную через SQL или специальные инструменты миграции.

2. **Изменение типов данных** — если вы изменили тип поля (например, с `string` на `int`), AutoMigrate не изменит тип в БД. Требуется ручная миграция.

3. **Сложные индексы** — AutoMigrate создаёт только простые индексы. Для составных индексов, частичных индексов или специфичных для БД индексов нужна ручная миграция.

4. **Ограничения и триггеры** — AutoMigrate не создаёт CHECK-ограничения, триггеры или специфичные для PostgreSQL функции.

5. **Версионирование миграций** — для production-систем нужны версионированные миграции (например, через `migrate` или другие инструменты) для отслеживания истории изменений БД.

**Решение:** Для сложных проектов используйте инструменты миграции типа `golang-migrate` или `Flyway`.

---

## 4. Чем Preload отличается от обычного Find/First? Когда его применять?

### Различие

#### Find/First без Preload:

```go
var user User
db.First(&user, 1)
// Результат: только сам user, Notes будет пустой слайс []
// SELECT * FROM users WHERE id = 1 LIMIT 1;
```

#### Find/First с Preload:

```go
var user User
db.Preload("Notes").First(&user, 1)
// Результат: user со всеми его заметками
// SELECT * FROM users WHERE id = 1 LIMIT 1;
// SELECT * FROM notes WHERE user_id = 1;  (дополнительный запрос)
```

**Ключевая разница:**
- **Без Preload:** выполняется 1 запрос, но связанные данные не загружаются (экономия памяти, но неполные данные)
- **С Preload:** выполняется 2+ запроса (N+1 проблема решена одним Preload), но вы получаете все необходимые данные

### Синтаксис Preload для разных уровней:

```go
// Загрузить заметки пользователя
db.Preload("Notes").First(&user, 1)

// Загрузить заметки и теги каждой заметки
db.Preload("Notes").Preload("Notes.Tags").First(&user, 1)

// С условиями (загрузить только активные заметки)
db.Preload("Notes", "deleted_at IS NULL").First(&user, 1)
```

### Когда применять Preload?

-  **Использовать Preload**, когда вам нужны связанные данные для отправки в API (например, в JSON-ответе)
-  Когда вы отправляете данные клиенту и хотите передать полную информацию
-  **Не использовать**, если связанные данные не нужны (экономит память и запросы)
- для очень больших слайсов (может привести к загрузке всего в памяти)

---

## 5. Как в GORM обработать ошибку нарушения уникального индекса? Что вернёт БД/драйвер?

### Ошибка нарушения уникального индекса

Когда вы пытаетесь создать запись с дублирующимся значением уникального поля, PostgreSQL вернёт ошибку.

```go
type User struct {
    Email string `gorm:"uniqueIndex"`  // Email должен быть уникальным
}

user := User{Email: "alice@example.com"}
db.Create(&user)
db.Create(&user)  // Ошибка! Email уже существует
```

### Что вернёт БД/драйвер?

**PostgreSQL драйвер вернёт ошибку типа `*pq.Error` с кодом `23505`:**

```
ERROR: duplicate key value violates unique constraint "users_email_key" (SQLSTATE 23505)
```

### Как обработать в коде:

```go
import (
    "github.com/lib/pq"
    "errors"
)

func (h *Handlers) CreateUser(w http.ResponseWriter, r *http.Request) {
    var user User
    // ... парсим JSON ...

    if err := h.db.Create(&user).Error; err != nil {
        // Проверяем, является ли это ошибкой уникального индекса
        var pqErr *pq.Error
        if errors.As(err, &pqErr) && pqErr.Code == "23505" {
            writeErr(w, http.StatusConflict, "email already exists")
            return
        }
        // Для других ошибок БД
        writeErr(w, http.StatusInternalServerError, "database error")
        return
    }

    writeJSON(w, http.StatusCreated, user)
}
```

### Альтернативный подход — FirstOrCreate:

Если вы не уверены, существует ли запись, используйте `FirstOrCreate`:

```go
user := User{Email: "alice@example.com", Name: "Alice"}
// Найдёт или создаст пользователя по Email
db.FirstOrCreate(&user, User{Email: user.Email})
// Результат: если email существует, вернёт существующего пользователя
//           если нет, создаст нового
```

### Общие коды ошибок PostgreSQL:

| Код | Ошибка | Значение |
|-----|--------|----------|
| 23505 | unique_violation | Нарушение уникального индекса |
| 23503 | foreign_key_violation | Нарушение внешнего ключа |
| 23502 | not_null_violation | Null в поле NOT NULL |
| 42P01 | undefined_table | Таблица не существует |

---

## Итоговый пример обработки ошибок в CreateUser:

```go
func (h *Handlers) CreateUser(w http.ResponseWriter, r *http.Request) {
    var in createUserReq
    if err := json.NewDecoder(r.Body).Decode(&in); err != nil {
        writeErr(w, http.StatusBadRequest, "invalid JSON")
        return
    }

    if in.Name == "" || in.Email == "" {
        writeErr(w, http.StatusBadRequest, "name and email are required")
        return
    }

    user := models.User{Name: in.Name, Email: in.Email}
    if err := h.db.Create(&user).Error; err != nil {
        var pqErr *pq.Error
        if errors.As(err, &pqErr) && pqErr.Code == "23505" {
            writeErr(w, http.StatusConflict, "email already exists")
        } else {
            writeErr(w, http.StatusInternalServerError, err.Error())
        }
        return
    }

    writeJSON(w, http.StatusCreated, user)
}
```
