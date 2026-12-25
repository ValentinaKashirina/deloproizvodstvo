# Логическая модель данных

Модель расширена во второй рейтинговой работе с пяти сущностей до десяти.

![ER-диаграмма](design/diagrams/06-er.png)

| Сущность | Что хранит | Главные связи |
| --- | --- | --- |
| document | Карточки документов всех трёх типов | Один документ имеет много поручений, файлов и записей истории |
| assignment | Поручения исполнителям | Связано с документом, руководителем и исполнителем |
| attachment | Сведения о файлах | Принадлежит одному документу |
| document_history | Кто, что и когда сделал | Связана с документом и сотрудником |
| user | Учётные записи сотрудников | Имеет одну роль и одно подразделение |
| role | Роли и права | Одна роль у многих сотрудников |
| department | Подразделения | Включает сотрудников и документы |
| correspondent | Внешние организации | Связан со многими документами |
| case_file | Дела номенклатуры | Содержит много документов |
| status | Справочник статусов | Один статус у многих документов |

## role

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | int | да | PK |
| `name` | varchar(50) | да |  |
| `permissions` | jsonb | да |  |

## department

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | int | да | PK |
| `name` | varchar(200) | да |  |

## user

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | int | да | PK |
| `full_name` | varchar(150) | да |  |
| `email` | varchar(254) | да |  |
| `role_id` | int | да | FK |
| `department_id` | int | да | FK |
| `is_active` | boolean | да |  |

## correspondent

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | int | да | PK |
| `name` | varchar(255) | да |  |
| `inn` | varchar(12) | нет |  |
| `email` | varchar(254) | нет |  |

## case_file

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | int | да | PK |
| `case_index` | varchar(20) | да |  |
| `title` | varchar(255) | да |  |
| `storage_years` | int | да |  |

## status

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | int | да | PK |
| `name` | varchar(50) | да |  |

## document

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | bigint | да | PK |
| `registration_number` | varchar(30) | нет | UK |
| `type` | varchar(10) | да |  |
| `kind` | varchar(50) | нет |  |
| `sender_number` | varchar(50) | нет |  |
| `delivery_method` | varchar(50) | нет |  |
| `subject` | varchar(500) | да |  |
| `created_at` | timestamp | да |  |
| `registered_at` | timestamp | нет |  |
| `due_date` | date | нет |  |
| `status_id` | int | да | FK |
| `author_id` | int | да | FK |
| `department_id` | int | да | FK |
| `correspondent_id` | int | нет | FK |
| `case_file_id` | int | нет | FK |

## assignment

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | bigint | да | PK |
| `document_id` | bigint | да | FK |
| `manager_id` | int | да | FK |
| `assignee_id` | int | да | FK |
| `resolution` | text | да |  |
| `due_date` | date | да |  |
| `result` | text | нет |  |
| `completed_at` | timestamp | нет |  |

## attachment

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | bigint | да | PK |
| `document_id` | bigint | да | FK |
| `file_name` | varchar(255) | да |  |
| `storage_path` | varchar(500) | да |  |
| `sha256` | char(64) | да |  |

## document_history

| Поле | Тип | Обязательное | Ключ |
| --- | --- | --- | --- |
| `id` | bigint | да | PK |
| `document_id` | bigint | да | FK |
| `user_id` | int | да | FK |
| `action` | varchar(255) | да |  |
| `created_at` | timestamp | да |  |
