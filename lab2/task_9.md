# Завдання 9. Baseline architecture v1.0

| Параметр | Значення |
| --- | --- |
| Назва baseline | `baseline architecture v1.0` |
| Система | університетська навчальна платформа |
| Обрана зміна | додати дедлайни до завдань |
| Бізнес-сервіси | `user-service`, `course-service`, `content-service`, `file-service`, `assignment-service`, `grade-service`, `notification-service` |
| Інфраструктурні компоненти | `API Gateway / Web UI`, `Event Broker`, object storage / окремий диск, локальна read-модель курсу |
| Основний принцип | приватне володіння даними сервісів |
| Причина прийняття baseline | архітектура лишається нескладною, але краще підтримує дедлайни, файли, події та ownership |

| Сервіс | Відповідальність | Власні дані | Основні API | Події | Критичність |
| --- | --- | --- | --- | --- | --- |
| `user-service` | користувачі, ролі, профілі, перший `superadmin` | `User`, `Role`, `Profile` | `GET /users/{id}`, `POST /admins/bootstrap` | `UserUpdated` | висока |
| `course-service` | курси, викладачі курсу, студенти курсу | `Course`, `CourseEnrollment` | `GET /courses/{id}`, `POST /courses/{id}/members` | `CourseEnrollmentChanged`, `CourseUpdated` | висока |
| `content-service` | текстові матеріали та структура матеріалів курсу | `Material`, `MaterialSection`, `MaterialFileRef` | `POST /courses/{courseId}/materials`, `GET /courses/{courseId}/materials` | `MaterialPublished` | середня |
| `file-service` | метадані файлів і доступ до файлового сховища | `FileMetadata`, `FileAccessPolicy` | `POST /files`, `GET /files/{fileId}` | - | середня |
| `assignment-service` | завдання, здані роботи, час здачі, майбутні дедлайни | `Assignment`, `Submission`, `submittedAt`, `deadlineAt`, `isLate` | `POST /courses/{courseId}/assignments`, `PATCH /assignments/{id}`, `POST /assignments/{id}/submissions`, `GET /submissions/{id}` | `AssignmentCreated`, `WorkSubmitted`, `AssignmentDeadlineSet`, `AssignmentDeadlineApproaching` | висока |
| `grade-service` | оцінки, коментарі, експорт результатів | `Grade`, `TeacherComment`, `GradeExport` | `POST /submissions/{submissionId}/grade`, `GET /courses/{courseId}/grades`, `POST /courses/{courseId}/grades/export` | `GradePublished` | висока |
| `notification-service` | повідомлення користувачам | `Notification`, `NotificationDeliveryStatus` | `GET /users/{userId}/notifications` | отримує події від `Event Broker` | середня |

| Дані | Власник | Як використовують інші сервіси |
| --- | --- | --- |
| Користувачі та ролі | `user-service` | через API або подію `UserUpdated` |
| Курси та учасники | `course-service` | через API або read-модель, оновлену подією `CourseEnrollmentChanged` |
| Матеріали | `content-service` | через API |
| Файли | `file-service` | через `fileId`, `downloadUrl`, object storage |
| Завдання і здані роботи | `assignment-service` | через API або події |
| Дедлайни та факт прострочення | `assignment-service` | через API або події; не дублюються як бізнес-логіка |
| Оцінки | `grade-service` | через API або подію `GradePublished` |
| Повідомлення | `notification-service` | приватні дані сервісу |

| Залежність | Тип | Призначення | Критичність |
| --- | --- | --- | --- |
| `course-service -> user-service` | REST | перевірка користувачів і ролей | середня |
| `content-service -> file-service` | REST | завантаження файлів матеріалів | висока |
| `assignment-service -> file-service` | REST | завантаження файлів зданих робіт | висока |
| `assignment-service -> course read model` | Data / Read model | перевірка доступу студента до курсу | висока |
| `grade-service -> assignment-service` | REST | отримання зданої роботи для оцінювання | висока |
| `grade-service -> file-service` | REST | збереження файлу експорту оцінок | середня |
| `assignment-service -> Event Broker` | Event | події завдань, здачі робіт і дедлайнів | висока |
| `course-service -> Event Broker` | Event | оновлення read-моделі курсу | середня |
| `Event Broker -> notification-service` | Event | створення повідомлень | середня |

| Ключовий контракт | Тип | Чи зачіпається дедлайнами |
| --- | --- | --- |
| `POST /courses/{courseId}/assignments` | REST | так, додається `deadlineAt` |
| `PATCH /assignments/{assignmentId}` | REST | так, додається редагування `deadlineAt` |
| `POST /assignments/{assignmentId}/submissions` | REST | так, додається `submittedLate` або `isLate` |
| `GET /submissions/{submissionId}` | REST | так, `grade-service` отримує `deadlineAt` і `isLate` |
| `AssignmentCreated` | Event | так, може отримати optional `deadlineAt` |
| `WorkSubmitted` | Event | так, може отримати `isLate` |
| `AssignmentDeadlineApproaching` | Event | так, нова подія для нагадувань |

| Зовнішні системи | Рішення baseline |
| --- | --- |
| Платіжні системи | не використовуються |
| Сертифікати | не використовуються |
| Перевірка на плагіат | не використовується |
| YouTube / зовнішнє відео | не входить у baseline, але може бути майбутнім розширенням для великих медіафайлів |
| Object storage / окремий диск | використовується для фізичного зберігання файлів |

| Компонент, зачеплений зміною з дедлайнами | Очікуваний вплив |
| --- | --- |
| `assignment-service` | нові поля `deadlineAt`, `submittedAt`, `isLate`; зміна API створення/редагування завдання |
| `notification-service` | нові повідомлення і нагадування про дедлайн |
| `grade-service` | відображення ознаки прострочення під час оцінювання |
| `course read model` | може використовуватися для вибору студентів, яким потрібно надіслати нагадування |
| `Event Broker` | передача подій `AssignmentDeadlineSet` і `AssignmentDeadlineApproaching` |

| Обмеження baseline | Залишковий ризик |
| --- | --- |
| Read-модель може бути не миттєво актуальною | Потрібно враховувати eventual consistency |
| Події можуть доставлятися повторно | Consumers мають бути ідемпотентними |
| Один `file-service` обслуговує різні типи файлів | Потрібно контролювати розмір, типи файлів і доступ |
| Дедлайни залежать від часу | Потрібно явно працювати з часовими зонами |
