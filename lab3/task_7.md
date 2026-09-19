# Завдання 7. Стани ключової бізнес-сутності

| Поле | Значення |
|---|---|
| Ключова сутність | `Submission` |
| Сервіс-власник | `assignment-service` |
| Чому обрана ця сутність | Дедлайни впливають не тільки на саме завдання, а насамперед на факт здачі роботи: чи студент здав її вчасно або після дедлайну |
| Основні поля | `submissionId`, `assignmentId`, `studentId`, `submittedAt`, `deadlineAt`, `isLate`, `status`, `fileIds`, `textAnswer` |

| Стан | Опис | Хто встановлює | API / подія | Наступні можливі стани |
|---|---|---|---|---|
| `NOT_SUBMITTED` | Студент ще не здав роботу | Система до факту здачі | - | `SUBMITTED`, `SUBMITTED_LATE` |
| `SUBMITTED` | Робота здана до дедлайну або дедлайн відсутній | `assignment-service` | `POST /assignments/{assignmentId}/submissions`, `WorkSubmitted` | `GRADED` |
| `SUBMITTED_LATE` | Робота здана після дедлайну | `assignment-service` | `POST /assignments/{assignmentId}/submissions`, `WorkSubmitted` | `GRADED` |
| `GRADED` | Викладач виставив оцінку | `grade-service` | `POST /submissions/{submissionId}/grade`, `GradePublished` | - |

```mermaid
stateDiagram-v2
    [*] --> NOT_SUBMITTED
    NOT_SUBMITTED --> SUBMITTED: SubmitWork before deadline
    NOT_SUBMITTED --> SUBMITTED_LATE: SubmitWork after deadline
    SUBMITTED --> GRADED: PublishGrade
    SUBMITTED_LATE --> GRADED: PublishGrade
```

| Перехід | Умова | Дані, які використовуються |
|---|---|---|
| `NOT_SUBMITTED -> SUBMITTED` | `submittedAt <= deadlineAt` або `deadlineAt = null` | `submittedAt`, `deadlineAt` |
| `NOT_SUBMITTED -> SUBMITTED_LATE` | `submittedAt > deadlineAt` | `submittedAt`, `deadlineAt` |
| `SUBMITTED -> GRADED` | Викладач виставив оцінку | `submissionId`, `score`, `comment` |
| `SUBMITTED_LATE -> GRADED` | Викладач виставив оцінку для простроченої роботи | `submissionId`, `score`, `comment`, `isLate` |

| Вплив зміни з дедлайнами | AS-IS | TO-BE |
|---|---|---|
| Дані | Є `submittedAt`, але немає `deadlineAt` і `isLate` | Додаються `deadlineAt` і `isLate` |
| Стани | `NOT_SUBMITTED`, `SUBMITTED`, `GRADED` | Додається `SUBMITTED_LATE` або еквівалентна ознака `isLate = true` |
| Правило переходу | Будь-яка здача переходить у `SUBMITTED` | Стан залежить від порівняння `submittedAt` і `deadlineAt` |
| Відображення викладачу | Викладач бачить факт здачі | Викладач бачить факт здачі та чи робота прострочена |
| Ризик | Низький | Середній через часові зони та єдине трактування дедлайну |
