# Завдання 10. Файл контрактної моделі

| Артефакт | Значення |
|---|---|
| Файл | [`contracts.yaml`](contracts.yaml) |
| Формат | YAML |
| Система | `university-learning-platform` |
| Версія | `1.0` |
| Обрана зміна | додати дедлайни до завдань |

| Розділ у `contracts.yaml` | Що містить |
|---|---|
| `selected_change` | Назва, опис і типи зміни |
| `scenarios` | AS-IS і TO-BE сценарії |
| `apis` | REST API, пов'язані зі сценарієм і дедлайнами |
| `events` | Події, producer/consumer та вплив зміни |
| `data_entities` | Сутності, власники та змінені поля |
| `states` | Стани ключової сутності `Submission` |
| `risks` | Ризики контрактів і способи зменшення ризику |

| Пов'язаний файл | Призначення |
|---|---|
| [`openapi.yaml`](openapi.yaml) | Формальний OpenAPI-опис REST endpoint-ів |
| [`contracts.yaml`](contracts.yaml) | Машинно-читана модель сценаріїв, API, подій, даних і ризиків |
