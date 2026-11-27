Начнём с выделения сущностей.

### Первое видение.

- Курс (id, название, описание, уровень сложности(начальный, средний, продвинутый), стоймость, максимальное количество студентов, модулИ)
- Модуль (id?, номер?, название, какого курса, уроки)
- Урок (id?, номер?, название, какого модуля, тип(видео, текст, интерактивное задание))
- Преподаватель (id, имя, специализация, рейтинг, курсы которые ведёт, количество проведённых курсов)
- Студент (id, имя, курсы которые проходит,)
- Прогресс (id студента, id курса, id урока, статус(не тронут?, начат, завершён))
- Отзыв (id студента, id курса, оценка, комментарий)
- Подписка? (id, id студента, дата начала, дата окончания, уровень доступа)

### После продумывания.

Некоторые важные идеи.
- Мы строим онлайн платформу. Туда приходят преподаватели. Они хотят создать и провести курсы. Значит курсы принадлежат преподавателям => teacher_id у курса. Курса без преподавателя быть не может.
- У курса есть датавремя начала. Конец, наверное, не обязателен, но возможен. Начало туда же. Но если есть конец, то начало обязано быть.
- Отзыв ставится курсу, и, соответственно, его преподавателю. Это одна оценка.
- Сегодняшняя дата между началом и концом (или конца нет) => курс активен. Если начала нет, курс не активен.
- У уроков, за которые нет оценивания работы студентом - mark - null.

---

Students
- id (PK)
- name

---

Teachers
- id (PK)
- name
- specialization

---

Courses
- id (PK)
- teacher_id (FK, NOT NULL)
- title
- direction (programming, design, marketing, languages)
- difficulty (beginner, intermediate, advanced)
- description
- price
- max_students
- started_at (nullable)
- ended_at (nullable)

---

Modules
- id (PK)
- course_id (FK)
- number
- title

UNIQUE(course_id, number)

---

Lessons
- id (PK)
- module_id (FK)
- number
- title
- type (video, text, interactive)

UNIQUE(module_id, number)

---

Reviews
- id (PK)
- student_id (FK)
- course_id (FK)
- rating (NOT NULL)
- comment

UNIQUE(student_id, course_id)
CHECK(rating BETWEEN 1 AND 5)

---

Subscriptions
- id (PK)
- student_id (FK)
- access_level (beginner, intermediate, advanced)
- plan_type (monthly, yearly)
- started_at (NOT NULL)
- ended_at (NOT NULL)

---

Certificates
- id (PK)
- enrollment_id (FK, UNIQUE, NOT NULL)
- issued_at (NOT NULL)

---

LessonsProgresses
- id (PK)
- enrollment_id (FK)
- lesson_id (FK)
- started_at
- completed_at (nullable)
- mark (nullable)
- time_spent_minutes

UNIQUE (enrollment_id, lesson_id)

---

Enrollments
- id (PK)
- student_id (FK)
- course_id (FK)
- enrolled_at
- completed_at (nullable)

UNIQUE(student_id, course_id)

---

```mermaid
erDiagram
    TEACHERS ||--o{ COURSES : ведут
    COURSES ||--o{ MODULES : содержат
    MODULES ||--o{ LESSONS : содержат

    COURSES ||--o{ ENROLLMENTS : имеют_записи
    COURSES ||--o{ REVIEWS : получают_отзывы

    STUDENTS ||--o{ ENROLLMENTS : оформляют_записи
    STUDENTS ||--o{ REVIEWS : оставляют
    STUDENTS ||--o{ SUBSCRIPTIONS : оформляют

    ENROLLMENTS ||--o{ LESSONS_PROGRESS : имеют_прогресс
    LESSONS ||--o{ LESSONS_PROGRESS : имеют_записи_о_прохождении

    ENROLLMENTS ||--o| CERTIFICATES : могут_иметь_сертификат
```
