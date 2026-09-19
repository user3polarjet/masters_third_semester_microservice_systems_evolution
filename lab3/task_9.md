# Завдання 9. Traceability matrix

| Крок сценарію | Сервіс / учасник | API / подія | Дані / сутність | AS-IS / TO-BE | Ризик | Коментар |
|---:|---|---|---|---|---|---|
| 1 | Викладач, Frontend | `POST /courses/{courseId}/assignments` | `Assignment` | AS-IS / TO-BE | Середній | У TO-BE додається `deadlineAt` |
| 2 | `assignment-service` | Внутрішня операція | `Assignment.deadlineAt` | TO-BE | Середній | Потрібно перевірити формат і часову зону дедлайну |
| 3 | `assignment-service` | `AssignmentCreated` | `Assignment` | AS-IS / TO-BE | Середній | У TO-BE подія може містити `deadlineAt` |
| 4 | `assignment-service` | `AssignmentDeadlineSet` | `Assignment.deadlineAt` | TO-BE | Середній | Нова подія для дедлайнів |
| 5 | `notification-service` | Обробка `AssignmentCreated` / `AssignmentDeadlineSet` | `Notification` | TO-BE | Середній | Студенти мають отримати інформацію про дедлайн |
| 6 | Студент, Frontend | `GET /assignments/{assignmentId}` | `Assignment`, `deadlineAt` | TO-BE | Низький | Студент бачить дедлайн у завданні |
| 7 | `assignment-service` | `AssignmentDeadlineApproaching` | `deadlineAt`, `recipientIds` | TO-BE | Середній | Потрібна коректна генерація нагадувань |
| 8 | `notification-service` | Обробка `AssignmentDeadlineApproaching` | `Notification` | TO-BE | Середній | Потрібна ідемпотентність, щоб не дублювати повідомлення |
| 9 | Студент, `file-service` | `POST /files` | `FileMetadata`, файл роботи | AS-IS / TO-BE | Середній | Перед дедлайном можливе зростання кількості завантажень |
| 10 | Студент, Frontend | `POST /assignments/{assignmentId}/submissions` | `Submission` | AS-IS / TO-BE | Високий | У TO-BE відповідь містить `isLate` |
| 11 | `assignment-service` | Внутрішня операція | `submittedAt`, `deadlineAt`, `isLate` | TO-BE | Високий | Ключова логіка зміни; не можна дублювати в інших сервісах |
| 12 | `assignment-service` | `WorkSubmitted` | `Submission`, `isLate` | AS-IS / TO-BE | Високий | У TO-BE подія може отримати поле `isLate` |
| 13 | `notification-service` | Обробка `WorkSubmitted` | `Notification` | AS-IS / TO-BE | Середній | Викладач бачить факт здачі та ознаку прострочення |
| 14 | Викладач, `assignment-service` | `GET /submissions/{submissionId}` | `Submission`, `deadlineAt`, `isLate` | AS-IS / TO-BE | Високий | `grade-service` і frontend залежать від стабільності відповіді |
| 15 | Викладач, `grade-service` | `POST /submissions/{submissionId}/grade` | `Grade`, `TeacherComment` | AS-IS / TO-BE | Середній | `grade-service` не має обчислювати `isLate` самостійно |
| 16 | `grade-service` | `GradePublished` | `Grade` | AS-IS / TO-BE | Низький | Подія майже не змінюється через дедлайни |

| Найбільш ризикова точка | Чому ризикова | Що аналізувати в наступній лабораторній |
|---|---|---|
| `POST /assignments/{assignmentId}/submissions` | Тут обчислюється `isLate`, і результат впливає на frontend, викладача, події та оцінювання | Залежності від `assignment-service`, вплив зміни response contract |
| `WorkSubmitted` | Подія може отримати нове поле `isLate`, від якого залежатимуть consumers | Producer-consumer граф, сумісність event payload |
| `GET /submissions/{submissionId}` | `grade-service` читає дані зданої роботи й ознаку прострочення | Вплив зміни на `grade-service` |
| `AssignmentDeadlineApproaching` | Нова подія, якої не було в AS-IS | Нові event edges у графі залежностей |
| `Assignment.deadlineAt` | Нове поле в даних завдання | Data node та залежності від нього |

| Елемент для графа залежностей | Тип вузла / ребра |
|---|---|
| `assignment-service` | Service node |
| `notification-service` | Service node |
| `grade-service` | Service node |
| `file-service` | Service node |
| `POST /courses/{courseId}/assignments` | REST edge |
| `POST /assignments/{assignmentId}/submissions` | REST edge |
| `GET /submissions/{submissionId}` | REST edge |
| `AssignmentCreated` | Event edge |
| `WorkSubmitted` | Event edge |
| `AssignmentDeadlineApproaching` | Event edge |
| `Assignment.deadlineAt` | Data node |
| `Submission.isLate` | Data node |
