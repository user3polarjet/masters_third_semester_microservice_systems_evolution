# Завдання 4. Sequence diagram для сценарію взаємодії

```mermaid
sequenceDiagram
    actor Teacher as Викладач
    actor Student as Студент
    participant FE as Frontend / API Gateway
    participant Assignment as assignment-service
    participant File as file-service
    participant Broker as Event Broker
    participant Notification as notification-service
    participant Grade as grade-service

    Teacher->>FE: Створює завдання з дедлайном
    FE->>Assignment: POST /courses/{courseId}/assignments
    Assignment->>Assignment: Зберегти Assignment з deadlineAt
    Assignment-->>FE: 201 Created

    Assignment-->>Broker: AssignmentCreated
    Assignment-->>Broker: AssignmentDeadlineSet
    Broker-->>Notification: AssignmentCreated / AssignmentDeadlineSet
    Notification-->>Student: Повідомлення про нове завдання з дедлайном

    Assignment-->>Broker: AssignmentDeadlineApproaching
    Broker-->>Notification: AssignmentDeadlineApproaching
    Notification-->>Student: Нагадування про наближення дедлайну

    Student->>FE: Завантажує файл роботи
    FE->>File: POST /files
    File-->>FE: fileId

    Student->>FE: Здає роботу
    FE->>Assignment: POST /assignments/{assignmentId}/submissions
    Assignment->>Assignment: Порівняти submittedAt з deadlineAt
    Assignment-->>FE: 201 Created + isLate

    Assignment-->>Broker: WorkSubmitted
    Broker-->>Notification: WorkSubmitted
    Notification-->>Teacher: Повідомлення про здану роботу

    Teacher->>FE: Відкриває здану роботу
    FE->>Assignment: GET /submissions/{submissionId}
    Assignment-->>FE: Submission + submittedAt + deadlineAt + isLate

    Teacher->>FE: Виставляє оцінку
    FE->>Grade: POST /submissions/{submissionId}/grade
    Grade-->>FE: 201 Created
    Grade-->>Broker: GradePublished
    Broker-->>Notification: GradePublished
    Notification-->>Student: Повідомлення про оцінку

    alt Некоректний дедлайн
        Assignment-->>FE: 400 INVALID_DEADLINE
    end

    alt Робота здана після дедлайну
        Assignment-->>FE: 201 Created + isLate=true
    end
```

| Тип взаємодії | Учасники | API / подія | Статус |
|---|---|---|---|
| REST | Frontend -> `assignment-service` | `POST /courses/{courseId}/assignments` | змінено |
| Event | `assignment-service` -> `Event Broker` | `AssignmentCreated` | змінено, може містити `deadlineAt` |
| Event | `assignment-service` -> `Event Broker` | `AssignmentDeadlineSet` | додано |
| Event | `assignment-service` -> `Event Broker` | `AssignmentDeadlineApproaching` | додано |
| REST | Frontend -> `file-service` | `POST /files` | без змін |
| REST | Frontend -> `assignment-service` | `POST /assignments/{assignmentId}/submissions` | змінено, у відповіді з'являється `isLate` |
| Event | `assignment-service` -> `Event Broker` | `WorkSubmitted` | змінено, може містити `isLate` |
| REST | Frontend -> `assignment-service` | `GET /submissions/{submissionId}` | змінено, повертає `deadlineAt` і `isLate` |
| REST | Frontend -> `grade-service` | `POST /submissions/{submissionId}/grade` | без змін |
| Event | `grade-service` -> `Event Broker` | `GradePublished` | без змін |

| Позначення | Пояснення |
|---|---|
| Основна нова взаємодія | `AssignmentDeadlineApproaching` для нагадування студентам |
| Основна змінена взаємодія | `POST /assignments/{assignmentId}/submissions`, бо система визначає `isLate` |
| Основний ризик | `notification-service` має коректно обробляти повторну доставку подій |
| Важливе правило | `grade-service` не обчислює прострочення самостійно, а читає `isLate` з `assignment-service` |
