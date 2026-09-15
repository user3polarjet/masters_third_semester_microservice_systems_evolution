# Завдання 10. Машинно-читаний опис архітектури

| Артефакт | Опис |
| --- | --- |
| Файл | [`architecture.yaml`](architecture.yaml) |
| Формат | YAML |
| Версія архітектури | `baseline architecture v1.0` |
| Система | університетська навчальна платформа |
| Обрана зміна | додати дедлайни до завдань |

| Розділ у `architecture.yaml` | Що містить |
| --- | --- |
| `system`, `version`, `description` | Назва системи, версія baseline та короткий опис |
| `services` | Сервіси, відповідальність, власні дані, API, залежності, події |
| `infrastructure` | `api-gateway`, `event-broker`, `object-storage`, `course-read-model` |
| `databases` | Приватні БД сервісів і їхні власники |
| `events` | Event-контракти, producer, consumers, версія та поля payload |
| `external_systems` | Зовнішні системи, які не входять у поточну baseline-модель |
| `selected_change` | Зміна з дедлайнами, зачеплені сервіси, контракти, дані та ризики |
