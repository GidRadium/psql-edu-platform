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
- У курса есть датавремя начала. Конец, наверное, не обязателен, но возможен.
- Отзыв ставится курсу, и, соответственно, его преподавателю. Это одна оценка.
- Сегодняшняя дата между началом и концом (или конца нет) => курс активен. Если начала нет, курс не активен.
- У уроков, за которые нет оценивания работы студентом - mark - null.

---

Students
- id
- name

---

Teachers
- id
- name
- specialization

---

Courses
- id
- teacher_id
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
- id
- course_id
- number
- title

---

Lessons
- id
- module_id
- title
- type (video, text, interactive)
- number

---

Reviews
- id
- student_id
- course_id 
- rating
- comment

---

Subscriptions
- id
- student_id
- access_level (beginner, intermediate, advanced)
- plan_type (monthly, yearly)
- started_at
- ended_at


---

LessonsProgresses
- id
- student_id
- lesson_id
- started_at
- completed_at (nullable)
- mark (nullable)
- time_spent_minutes

---

Enrollments
- id
- student_id
- course_id
- enrolled_at
- completed_at (nullable)

---

Certificates
- id
- enrollment_id
- issued_at
