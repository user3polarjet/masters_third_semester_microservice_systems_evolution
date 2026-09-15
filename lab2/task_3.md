# Завдання 3. Матриця залежностей сервісів

| Сервіс / залежить від | `user-service` | `course-service` | `content-service` | `file-service` | `assignment-service` | `grade-service` | `notification-service` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `user-service` | - | - | - | - | - | - | - |
| `course-service` | REST | - | - | - | - | - | Event |
| `content-service` | - | - | - | REST | - | - | Event |
| `file-service` | - | - | - | - | - | - | - |
| `assignment-service` | - | REST | - | REST | - | - | Event |
| `grade-service` | - | - | - | - | REST | - | Event |
| `notification-service` | - | - | - | - | - | - | - |

| Тип залежності | Кількість | Де проявляється |
| --- | --- | --- |
| REST | 5 | `course-service -> user-service`, `content-service -> file-service`, `assignment-service -> course-service`, `assignment-service -> file-service`, `grade-service -> assignment-service` |
| Event | 4 | `course-service -> notification-service`, `content-service -> notification-service`, `assignment-service -> notification-service`, `grade-service -> notification-service` |
| DB | 0 | Спільного доступу до однієї БД між сервісами немає |
| External API | 0 | Зовнішні інтеграції в початковій моделі не використовуються |
| Config | 0 | Спільна конфігурація між сервісами не розглядається як бізнес-залежність |
| Усього | 9 | 5 синхронних і 4 асинхронні залежності |

| Показник | Значення |
| --- | --- |
| Сервіс із найбільшою кількістю вихідних залежностей | `assignment-service` - 3 залежності |
| Сервіс із найбільшою кількістю вхідних залежностей | `notification-service` - 4 вхідні події |
| Найкритичніша синхронна залежність | `grade-service -> assignment-service`, бо оцінювання потребує доступу до зданої роботи |
| Найкритичніша залежність для зміни з дедлайнами | `assignment-service -> notification-service`, бо нагадування про дедлайн залежать від подій завдань |
| Потенційно зайва синхронна залежність | `assignment-service -> course-service`, якщо перевірка доступу виконується для кожної здачі роботи |
| Циклічні залежності | Не виявлено |
| Залежності через спільну БД | Не виявлено |

| Залежність | Ризик | Можливе покращення |
| --- | --- | --- |
| `assignment-service -> course-service` | Здача роботи залежить від доступності `course-service` | Використати локальну read-модель учасників курсу |
| `assignment-service -> notification-service` | Створення завдання може бути пов'язане зі створенням повідомлення | Передавати повідомлення через `Event Broker` |
| `grade-service -> assignment-service` | Оцінювання залежить від доступу до зданої роботи | Залишити REST-виклик, але не дозволяти `grade-service` змінювати роботу |
| `content-service -> file-service` | Недоступність `file-service` блокує завантаження матеріалів | Файли зберігати в окремому object storage, а в сервісі тримати метадані |
| Події до `notification-service` | `notification-service` має багато вхідних залежностей | Зробити його асинхронним consumer сервісом, який не блокує основні операції |
