# Завдання 2. AS-IS сценарій роботи системи

| Поле | Значення |
|---|---|
| Назва сценарію | Створення завдання та здача роботи без дедлайну |
| Стан системи | До внесення зміни з дедлайнами |
| Ініціатори | Викладач, студент |
| Основна сутність | `Submission` |
| Основний сервіс | `assignment-service` |
| Додаткові сервіси | `course-service`, `file-service`, `grade-service`, `notification-service` |
| Що відсутнє в AS-IS | У завдання немає поля `deadlineAt`; система не визначає, чи робота здана вчасно або із запізненням |

| Крок | Учасник / сервіс | Дія | API / подія | Дані | Результат |
|---:|---|---|---|---|---|
| 1 | Викладач | Відкриває курс і створює завдання | `POST /courses/{courseId}/assignments` | `courseId`, `teacherId`, `title`, `description`, `fileIds` | Створено завдання без дедлайну |
| 2 | `assignment-service` | Зберігає завдання | Внутрішня операція | `Assignment` | Завдання отримує `assignmentId` |
| 3 | `assignment-service` | Публікує подію про створення завдання | `AssignmentCreated` | `assignmentId`, `courseId`, `teacherId`, `title`, `occurredAt` | Інші сервіси можуть відреагувати на створення завдання |
| 4 | `notification-service` | Створює повідомлення студентам курсу | Обробка `AssignmentCreated` | `courseId`, `assignmentId`, `title` | Студенти бачать повідомлення про нове завдання |
| 5 | Студент | Відкриває завдання | `GET /assignments/{assignmentId}` | `assignmentId`, `studentId` | Студент бачить опис завдання та прикріплені файли |
| 6 | Студент | Завантажує файл роботи, якщо потрібно | `POST /files` | `studentId`, `fileName`, `contentType`, `binaryContent` | `file-service` повертає `fileId` |
| 7 | Студент | Здає роботу | `POST /assignments/{assignmentId}/submissions` | `assignmentId`, `studentId`, `textAnswer`, `fileIds` | Створено здану роботу |
| 8 | `assignment-service` | Фіксує факт здачі | Внутрішня операція | `Submission`, `submittedAt`, `status = SUBMITTED` | Робота збережена без перевірки дедлайну |
| 9 | `assignment-service` | Публікує подію про здачу роботи | `WorkSubmitted` | `submissionId`, `assignmentId`, `studentId`, `submittedAt` | Викладач або система повідомлень можуть відреагувати |
| 10 | `notification-service` | Повідомляє викладача про здану роботу | Обробка `WorkSubmitted` | `submissionId`, `assignmentId`, `studentId` | Викладач бачить, що студент здав роботу |
| 11 | Викладач | Відкриває здану роботу | `GET /submissions/{submissionId}` | `submissionId` | Викладач бачить відповідь студента і файли |
| 12 | Викладач | Виставляє оцінку | `POST /submissions/{submissionId}/grade` | `submissionId`, `teacherId`, `score`, `comment` | Створено оцінку |
| 13 | `grade-service` | Публікує подію про оцінку | `GradePublished` | `gradeId`, `submissionId`, `studentId`, `score`, `gradedAt` | Студент може отримати повідомлення |
| 14 | `notification-service` | Повідомляє студента про оцінку | Обробка `GradePublished` | `studentId`, `score` | Студент бачить повідомлення про оцінку |

| Сервіс | Участь у AS-IS сценарії |
|---|---|
| `assignment-service` | Створює завдання, приймає здану роботу, зберігає `Submission`, публікує `AssignmentCreated` і `WorkSubmitted` |
| `file-service` | Зберігає файли матеріалів або студентської роботи |
| `grade-service` | Зберігає оцінку та коментар викладача |
| `notification-service` | Надсилає повідомлення про нове завдання, здану роботу та оцінку |
| `course-service` | Надає контекст курсу та учасників курсу |

| API / подія | Тип | Роль у сценарії |
|---|---|---|
| `POST /courses/{courseId}/assignments` | REST API | Створення завдання |
| `GET /assignments/{assignmentId}` | REST API | Перегляд завдання студентом |
| `POST /files` | REST API | Завантаження файлу роботи |
| `POST /assignments/{assignmentId}/submissions` | REST API | Здача роботи |
| `GET /submissions/{submissionId}` | REST API | Перегляд зданої роботи викладачем |
| `POST /submissions/{submissionId}/grade` | REST API | Виставлення оцінки |
| `AssignmentCreated` | Event | Повідомлення про створення завдання |
| `WorkSubmitted` | Event | Повідомлення про здачу роботи |
| `GradePublished` | Event | Повідомлення про виставлення оцінки |

| Стан `Submission` | Опис | Хто встановлює |
|---|---|---|
| `NOT_SUBMITTED` | Студент ще не здав роботу | Система до факту здачі |
| `SUBMITTED` | Студент здав роботу | `assignment-service` |
| `GRADED` | Викладач виставив оцінку | `grade-service` |

| Альтернативна ситуація | Результат |
|---|---|
| Студент не має доступу до курсу | `assignment-service` або read-модель курсу відхиляє здачу роботи |
| Файл має непідтримуваний тип або завеликий розмір | `file-service` повертає помилку |
| Завдання не існує | `assignment-service` повертає `404` |
| Робота вже здана | `assignment-service` може повернути `409` або оновити існуючу відповідь залежно від правил системи |
