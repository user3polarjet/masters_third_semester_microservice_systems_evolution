# Завдання 3. TO-BE сценарій після внесення зміни

| Поле | Значення |
|---|---|
| Назва сценарію | Створення завдання та здача роботи з дедлайном |
| Стан системи | Після внесення зміни з дедлайнами |
| Ініціатори | Викладач, студент, система нагадувань |
| Основна сутність | `Submission` |
| Основний сервіс | `assignment-service` |
| Нові дані | `deadlineAt`, `isLate` |
| Нові події | `AssignmentDeadlineSet`, `AssignmentDeadlineApproaching` |

| Крок | Учасник / сервіс | Дія | API / подія | Дані | Результат |
|---:|---|---|---|---|---|
| 1 | Викладач | Створює завдання і вказує дедлайн | `POST /courses/{courseId}/assignments` | `courseId`, `teacherId`, `title`, `description`, `fileIds`, `deadlineAt` | Створено завдання з дедлайном |
| 2 | `assignment-service` | Зберігає завдання | Внутрішня операція | `Assignment`, `deadlineAt` | Дедлайн стає частиною завдання |
| 3 | `assignment-service` | Публікує подію про створення завдання | `AssignmentCreated` | `assignmentId`, `courseId`, `title`, `deadlineAt`, `occurredAt` | Інші сервіси отримують інформацію про завдання |
| 4 | `assignment-service` | Публікує подію про встановлений дедлайн | `AssignmentDeadlineSet` | `assignmentId`, `courseId`, `deadlineAt` | Система може планувати нагадування |
| 5 | `notification-service` | Повідомляє студентів про нове завдання з дедлайном | Обробка `AssignmentCreated` або `AssignmentDeadlineSet` | `courseId`, `assignmentId`, `deadlineAt` | Студенти бачать дедлайн у повідомленні |
| 6 | Студент | Відкриває завдання | `GET /assignments/{assignmentId}` | `assignmentId`, `studentId` | Студент бачить опис завдання і дедлайн |
| 7 | `assignment-service` | Перед наближенням дедлайну створює подію нагадування | `AssignmentDeadlineApproaching` | `assignmentId`, `courseId`, `deadlineAt`, `recipientIds` | `notification-service` може надіслати нагадування |
| 8 | `notification-service` | Надсилає нагадування студентам | Обробка `AssignmentDeadlineApproaching` | `recipientIds`, `deadlineAt` | Студенти отримують повідомлення про наближення дедлайну |
| 9 | Студент | Завантажує файл роботи, якщо потрібно | `POST /files` | `studentId`, `fileName`, `contentType`, `binaryContent` | `file-service` повертає `fileId` |
| 10 | Студент | Здає роботу | `POST /assignments/{assignmentId}/submissions` | `assignmentId`, `studentId`, `textAnswer`, `fileIds` | Створено здану роботу |
| 11 | `assignment-service` | Фіксує час здачі та порівнює його з дедлайном | Внутрішня операція | `submittedAt`, `deadlineAt` | Визначено `isLate = true/false` |
| 12 | `assignment-service` | Публікує подію про здачу роботи | `WorkSubmitted` | `submissionId`, `assignmentId`, `studentId`, `submittedAt`, `isLate` | Інші сервіси отримують факт здачі та ознаку прострочення |
| 13 | `notification-service` | Повідомляє викладача про здану роботу | Обробка `WorkSubmitted` | `submissionId`, `studentId`, `isLate` | Викладач бачить, чи робота здана після дедлайну |
| 14 | Викладач | Відкриває здану роботу | `GET /submissions/{submissionId}` | `submissionId` | Відповідь містить `submittedAt`, `deadlineAt`, `isLate` |
| 15 | Викладач | Виставляє оцінку | `POST /submissions/{submissionId}/grade` | `submissionId`, `teacherId`, `score`, `comment` | Створено оцінку |
| 16 | `grade-service` | Публікує подію про оцінку | `GradePublished` | `gradeId`, `submissionId`, `studentId`, `score`, `gradedAt` | Студент може отримати повідомлення про оцінку |

| Елемент | AS-IS | TO-BE | Тип зміни |
|---|---|---|---|
| Створення завдання | Завдання створюється без дедлайну | Викладач може передати `deadlineAt` | змінено |
| Дані завдання | `title`, `description`, `fileIds` | додано `deadlineAt` | додано |
| Здача роботи | Фіксується тільки `submittedAt` | Фіксується `submittedAt` і обчислюється `isLate` | змінено |
| Перегляд зданої роботи | Викладач бачить відповідь і файли | Викладач також бачить, чи робота здана після дедлайну | змінено |
| Повідомлення | Нове завдання, здана робота, оцінка | Додаються повідомлення про дедлайн і нагадування | змінено |
| Події | `AssignmentCreated`, `WorkSubmitted`, `GradePublished` | додаються `AssignmentDeadlineSet`, `AssignmentDeadlineApproaching`; `WorkSubmitted` може містити `isLate` | додано / змінено |
| Стани `Submission` | `NOT_SUBMITTED`, `SUBMITTED`, `GRADED` | додається стан `SUBMITTED_LATE` або ознака `isLate` | додано |

| Новий або змінений API / подія | Тип | Зміна |
|---|---|---|
| `POST /courses/{courseId}/assignments` | REST API | Додається необов'язкове поле `deadlineAt` |
| `PATCH /assignments/{assignmentId}` | REST API | Додається можливість змінити `deadlineAt` |
| `POST /assignments/{assignmentId}/submissions` | REST API | У відповідь додається `isLate` або `submittedLate` |
| `GET /submissions/{submissionId}` | REST API | У відповідь додаються `deadlineAt` і `isLate` |
| `AssignmentDeadlineSet` | Event | Нова подія про встановлення дедлайну |
| `AssignmentDeadlineApproaching` | Event | Нова подія для нагадувань |
| `WorkSubmitted` | Event | Payload може отримати поле `isLate` |

| Нова помилка | Де виникає | Причина |
|---|---|---|
| `INVALID_DEADLINE` | `POST /courses/{courseId}/assignments`, `PATCH /assignments/{assignmentId}` | Дедлайн має некоректний формат або знаходиться в минулому |
| `DEADLINE_UPDATE_CONFLICT` | `PATCH /assignments/{assignmentId}` | Викладач змінює дедлайн після того, як вже є здані роботи |
| `SUBMISSION_AFTER_DEADLINE` | `POST /assignments/{assignmentId}/submissions` | Робота здана після дедлайну; це не блокує здачу, але позначає її як прострочену |
