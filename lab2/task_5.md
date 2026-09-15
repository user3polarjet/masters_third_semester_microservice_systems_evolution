# Завдання 5. Покращена версія архітектури

| Було в початковій моделі | Стало в покращеній архітектурі | Яку проблему виправляє | Новий компроміс |
| --- | --- | --- | --- |
| Сервіси мають власні БД, але це не було явно показано на схемі | Для кожного сервісу явно фіксується приватна БД | Зменшує ризик `Shared Database` і нечіткого ownership | Потрібно підтримувати інтеграції між сервісами через API або події |
| `assignment-service` може часто викликати `course-service` для перевірки доступу | `assignment-service` використовує локальну read-модель учасників курсу | Зменшує трафік і ризик `Chatty Services` | Read-модель може бути не миттєво актуальною |
| Події напряму прив'язані до `notification-service` | Події проходять через `Event Broker` | Зменшує синхронне зчеплення та ризик distributed monolith | Потрібно враховувати повторну доставку подій |
| `notification-service` може бути частиною основного сценарію | `notification-service` працює як асинхронний consumer подій | Повідомлення не блокують створення завдань, здачу робіт і виставлення оцінок | Повідомлення можуть приходити з невеликою затримкою |
| Файли логічно є частиною матеріалів і робіт | `file-service` зберігає тільки метадані, а фізичні файли винесені в object storage або окремий диск | Великі файли не перевантажують БД сервісів | Потрібно окремо керувати доступом до файлів |
| Не визначено, хто рахує прострочення | `assignment-service` є власником `deadlineAt`, `submittedAt` і `isLate` | Усуває дублювання бізнес-логіки між `assignment-service`, `grade-service` і `notification-service` | Інші сервіси залежать від контрактів `assignment-service` |
| Не описано перше створення адміністратора | `user-service` має процедуру bootstrap для `superadmin` | Вирішує проблему системи без жодного адміністратора | Потрібно захистити bootstrap-процедуру |
| Експорт оцінок не був явно закріплений за сервісом | `grade-service` відповідає за експорт CSV/XLSX | Експорт лишається поруч із власником оцінок | `grade-service` може потребувати доступу до мінімальних даних курсу й студентів |

```mermaid
flowchart LR
    Student[Студент]
    Teacher[Викладач]
    Admin[Адміністратор]

    Gateway[API Gateway / Web UI]
    Broker[[Event Broker]]

    UserService[user-service]
    CourseService[course-service]
    ContentService[content-service]
    FileService[file-service]
    AssignmentService[assignment-service]
    GradeService[grade-service]
    NotificationService[notification-service]

    UserDb[(user-db)]
    CourseDb[(course-db)]
    ContentDb[(content-db)]
    FileDb[(file-db)]
    AssignmentDb[(assignment-db)]
    GradeDb[(grade-db)]
    NotificationDb[(notification-db)]

    CourseReadModel[(course read model)]
    ObjectStorage[(object storage / separate disk)]

    Student --> Gateway
    Teacher --> Gateway
    Admin --> Gateway

    Gateway --> UserService
    Gateway --> CourseService
    Gateway --> ContentService
    Gateway --> AssignmentService
    Gateway --> GradeService
    Gateway --> NotificationService

    UserService --> UserDb
    CourseService --> CourseDb
    ContentService --> ContentDb
    FileService --> FileDb
    FileService --> ObjectStorage
    AssignmentService --> AssignmentDb
    GradeService --> GradeDb
    NotificationService --> NotificationDb

    CourseService -->|перевірка ролей| UserService
    ContentService -->|файли матеріалів| FileService
    AssignmentService -->|файли робіт| FileService
    AssignmentService -.->|читає доступ до курсу| CourseReadModel
    GradeService -->|дані зданої роботи| AssignmentService

    CourseService -.->|CourseEnrollmentChanged| Broker
    ContentService -.->|MaterialPublished| Broker
    AssignmentService -.->|AssignmentCreated / WorkSubmitted| Broker
    AssignmentService -.->|AssignmentDeadlineSet| Broker
    GradeService -.->|GradePublished| Broker

    Broker -.-> NotificationService
    Broker -.-> CourseReadModel
```

| Елемент baseline | Рішення |
| --- | --- |
| Кількість бізнес-сервісів | Залишається 7, нові бізнес-сервіси не додаються |
| Інфраструктурні компоненти | Додаються `Event Broker`, object storage / окремий диск, локальна read-модель курсу |
| Власник дедлайнів | `assignment-service` |
| Власник оцінок | `grade-service` |
| Власник файлів | `file-service` для метаданих, object storage для фізичних файлів |
| Власник користувачів і ролей | `user-service` |
| Основне покращення для дедлайнів | Дедлайни змінюють переважно `assignment-service`, а повідомлення й read-моделі оновлюються через події |
