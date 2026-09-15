# Завдання 7. Ключові API- та event-контракти

| REST-контракт | Ініціатор | Виконавець | Метод і endpoint | Основні поля запиту | Основні поля відповіді | Помилки | Критичність | Вплив зміни з дедлайнами |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Створення завдання | Frontend / викладач | `assignment-service` | `POST /courses/{courseId}/assignments` | `courseId`, `teacherId`, `title`, `description`, `fileIds` | `assignmentId`, `courseId`, `status`, `createdAt` | `400`, `403`, `404`, `500` | висока | До запиту й відповіді додається поле `deadlineAt` |
| Редагування завдання | Frontend / викладач | `assignment-service` | `PATCH /assignments/{assignmentId}` | `title`, `description`, `fileIds` | `assignmentId`, `status`, `updatedAt` | `400`, `403`, `404`, `409`, `500` | висока | Додається можливість змінити `deadlineAt`; потрібна перевірка, чи вже є здані роботи |
| Здача роботи | Frontend / студент | `assignment-service` | `POST /assignments/{assignmentId}/submissions` | `assignmentId`, `studentId`, `textAnswer`, `fileIds` | `submissionId`, `assignmentId`, `studentId`, `submittedAt`, `status` | `400`, `403`, `404`, `409`, `500` | висока | У відповідь додається `submittedLate` або `isLate` |
| Отримання зданої роботи для оцінювання | `grade-service` | `assignment-service` | `GET /submissions/{submissionId}` | `submissionId` | `submissionId`, `assignmentId`, `studentId`, `submittedAt`, `fileIds`, `status` | `403`, `404`, `500` | висока | `grade-service` отримує `deadlineAt` і `isLate`, але не обчислює їх самостійно |
| Виставлення оцінки | Frontend / викладач | `grade-service` | `POST /submissions/{submissionId}/grade` | `submissionId`, `teacherId`, `score`, `comment` | `gradeId`, `submissionId`, `score`, `status`, `gradedAt` | `400`, `403`, `404`, `409`, `500` | висока | У формі оцінювання може показуватися, чи робота здана після дедлайну |
| Завантаження файлу | Frontend / студент або викладач | `file-service` | `POST /files` | `ownerId`, `fileName`, `contentType`, `size`, `binaryContent` | `fileId`, `downloadUrl`, `createdAt` | `400`, `403`, `413`, `415`, `500` | середня | Непрямий вплив: перед дедлайном можливе зростання кількості одночасних завантажень |

| Event-контракт | Producer | Consumers | Коли виникає | Версія | Основні поля події | Критичність | Вплив зміни з дедлайнами |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `AssignmentCreated` | `assignment-service` | `notification-service`, read-модель курсу | Після створення завдання | `v1` | `eventId`, `assignmentId`, `courseId`, `teacherId`, `title`, `occurredAt` | висока | У `v2` може бути додано `deadlineAt` |
| `WorkSubmitted` | `assignment-service` | `notification-service`, `grade-service` | Після здачі роботи студентом | `v1` | `eventId`, `submissionId`, `assignmentId`, `courseId`, `studentId`, `submittedAt`, `occurredAt` | висока | Додається поле `isLate` або `submittedLate` |
| `GradePublished` | `grade-service` | `notification-service` | Після виставлення оцінки | `v1` | `eventId`, `gradeId`, `submissionId`, `assignmentId`, `studentId`, `score`, `gradedAt` | висока | Прямо не змінюється, але повідомлення може містити інформацію про прострочення |
| `CourseEnrollmentChanged` | `course-service` | read-модель курсу, `notification-service` | Після додавання або видалення учасника курсу | `v1` | `eventId`, `courseId`, `userId`, `role`, `action`, `occurredAt` | середня | Потрібна для локальної перевірки доступу до завдання без частих REST-викликів |
| `AssignmentDeadlineApproaching` | `assignment-service` | `notification-service` | Перед наближенням дедлайну | `v1` | `eventId`, `assignmentId`, `courseId`, `deadlineAt`, `recipientIds`, `occurredAt` | середня | Нова подія, яка з'являється після реалізації дедлайнів |

| Контракт | Ризик несумісної зміни | Як зменшити ризик |
| --- | --- | --- |
| `POST /courses/{courseId}/assignments` | Старі клієнти можуть не передавати `deadlineAt` | Зробити `deadlineAt` необов'язковим на першій версії API |
| `POST /assignments/{assignmentId}/submissions` | Зміна відповіді може вплинути на frontend і `grade-service` | Додавати нові поля без видалення старих |
| `GET /submissions/{submissionId}` | `grade-service` може почати залежати від деталей `assignment-service` | Повертати тільки мінімальні поля для оцінювання |
| `AssignmentCreated` | Додавання `deadlineAt` може зламати старих consumers | Версіонувати подію або додавати поле як optional |
| `WorkSubmitted` | Різні consumers можуть по-різному трактувати прострочення | Передавати готове поле `isLate` від `assignment-service` |
