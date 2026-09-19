# Завдання 6. Event-контракти

| Подія | Версія | Producer | Consumers | Коли створюється | Основні поля payload | AS-IS / TO-BE | Чи змінюється через дедлайни | Ризик для consumer-ів |
|---|---|---|---|---|---|---|---|---|
| `AssignmentCreated` | `1.0` | `assignment-service` | `notification-service` | Після створення завдання | `eventId`, `assignmentId`, `courseId`, `teacherId`, `title`, `occurredAt` | AS-IS / TO-BE | Так, у TO-BE може додатися `deadlineAt` | Середній |
| `AssignmentDeadlineSet` | `1.0` | `assignment-service` | `notification-service` | Після створення або оновлення дедлайну | `eventId`, `assignmentId`, `courseId`, `deadlineAt`, `occurredAt` | TO-BE | Нова подія | Середній |
| `AssignmentDeadlineApproaching` | `1.0` | `assignment-service` | `notification-service` | Перед наближенням дедлайну | `eventId`, `assignmentId`, `courseId`, `deadlineAt`, `recipientIds`, `occurredAt` | TO-BE | Нова подія | Середній |
| `WorkSubmitted` | `1.0` | `assignment-service` | `notification-service`, `grade-service` | Після здачі роботи студентом | `eventId`, `submissionId`, `assignmentId`, `courseId`, `studentId`, `submittedAt`, `occurredAt` | AS-IS / TO-BE | Так, у TO-BE може додатися `isLate` | Високий |
| `GradePublished` | `1.0` | `grade-service` | `notification-service` | Після виставлення оцінки | `eventId`, `gradeId`, `submissionId`, `assignmentId`, `studentId`, `score`, `gradedAt` | AS-IS / TO-BE | Ні, але повідомлення може враховувати прострочення | Низький |

| Подія | Приклад payload |
|---|---|
| `AssignmentCreated` | `{"eventId":"event-1","assignmentId":"assignment-123","courseId":"course-101","teacherId":"teacher-1","title":"Лабораторна робота 3","deadlineAt":"2026-10-01T20:00:00Z","occurredAt":"2026-09-19T12:00:00Z"}` |
| `AssignmentDeadlineSet` | `{"eventId":"event-2","assignmentId":"assignment-123","courseId":"course-101","deadlineAt":"2026-10-01T20:00:00Z","occurredAt":"2026-09-19T12:00:05Z"}` |
| `AssignmentDeadlineApproaching` | `{"eventId":"event-3","assignmentId":"assignment-123","courseId":"course-101","deadlineAt":"2026-10-01T20:00:00Z","recipientIds":["student-7","student-8"],"occurredAt":"2026-10-01T18:00:00Z"}` |
| `WorkSubmitted` | `{"eventId":"event-4","submissionId":"submission-456","assignmentId":"assignment-123","courseId":"course-101","studentId":"student-7","submittedAt":"2026-10-01T20:30:00Z","isLate":true,"occurredAt":"2026-10-01T20:30:01Z"}` |
| `GradePublished` | `{"eventId":"event-5","gradeId":"grade-55","submissionId":"submission-456","assignmentId":"assignment-123","studentId":"student-7","score":87,"gradedAt":"2026-10-02T10:00:00Z"}` |

| Зміна події | Сумісність | Рекомендація |
|---|---|---|
| Додати optional `deadlineAt` у `AssignmentCreated` | Сумісна | Не видаляти старі поля; consumer-и мають ігнорувати невідомі поля |
| Додати `isLate` у `WorkSubmitted` | Сумісна, якщо поле optional | `assignment-service` має бути єдиним джерелом значення `isLate` |
| Додати нову подію `AssignmentDeadlineSet` | Сумісна | Старі consumer-и можуть її не обробляти |
| Додати нову подію `AssignmentDeadlineApproaching` | Сумісна | `notification-service` має бути ідемпотентним |
| Перейменувати `WorkSubmitted` або змінити тип `submittedAt` | Несумісна | Потрібна нова версія події |

| Producer-consumer зв'язок | Призначення |
|---|---|
| `assignment-service -> notification-service` | Повідомлення про нові завдання, дедлайни, нагадування і здані роботи |
| `assignment-service -> grade-service` | Передача факту здачі роботи для подальшого оцінювання |
| `grade-service -> notification-service` | Повідомлення студента про виставлену оцінку |
