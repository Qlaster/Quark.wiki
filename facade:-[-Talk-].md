# Talk — иерархический фасад для сообщений  
  
`Talk` — универсальный фасад для организации иерархических сообщений по схеме **blog → post → message**. Подходит для блогов, систем поддержки, заявок с сайта, рабочих чатов, комментариев к задачам и любых других сценариев, где нужна структура «канал → тема → сообщения».  
  
---  
  
## Содержание  
  
1. [Установка и конфигурация](#установка-и-конфигурация)  
2. [Схема базы данных](#схема-базы-данных)  
3. [Иерархия объектов](#иерархия-объектов)  
4. [API — Blog](#api--blog)  
5. [API — Post](#api--post)  
6. [API — Message](#api--message)  
7. [Фильтрация через select()](#фильтрация-через-select)  
8. [JSON-поля: files, tags, meta](#json-поля-files-tags-meta)  
9. [Polling — получение новых сообщений](#polling--получение-новых-сообщений)  
10. [Примеры по сценариям](#примеры-по-сценариям)  
11. [Именование slug](#именование-slug)  
  
---  
  
## Установка и конфигурация  
  
Фасад подключается автоматически через `engine/facades/talk.ini`:  
  
```ini  
[db]  
name = "review"  
  
[table]  
blogs    = "talk_blogs"  
posts    = "talk_posts"  
messages = "talk_messages"  
```  
  
Таблицы создаются автоматически при первом обращении к фасаду. Менять имена таблиц можно в `talk.ini` — это позволяет держать несколько независимых экземпляров Talk в одной БД.  
  
Доступ в коде:  
  
```php  
$APP->talk  
```  
  
---  
  
## Схема базы данных  
  
### `talk_blogs` — каналы / пространства  
  
| Поле | Тип | Описание |  
|---|---|---|  
| `id` | INTEGER PK | Внутренний идентификатор |  
| `name` | TEXT UNIQUE | Slug-идентификатор (`support`, `general`, `leads`) |  
| `title` | TEXT | Человекочитаемое название |  
| `tags` | TEXT (JSON) | Массив меток для группировки |  
| `meta` | TEXT (JSON) | Произвольные расширения |  
| `created` | INTEGER | Unix timestamp создания |  
| `updated` | INTEGER | Unix timestamp последнего изменения |  
| `archived` | INTEGER | 0 = активен, 1 = в архиве |  
  
### `talk_posts` — темы / тикеты / статьи  
  
| Поле | Тип | Описание |  
|---|---|---|  
| `id` | INTEGER PK | Внутренний идентификатор |  
| `blog_id` | INTEGER FK | Ссылка на блог (CASCADE DELETE) |  
| `name` | TEXT | Slug поста, уникальный в пределах блога |  
| `title` | TEXT | Заголовок темы / обращения |  
| `author` | TEXT | Автор: email, логин или имя |  
| `status` | TEXT | Статус: `open`, `in_progress`, `closed`, `resolved` |  
| `files` | TEXT (JSON) | Прикреплённые файлы |  
| `tags` | TEXT (JSON) | Метки для фильтрации |  
| `meta` | TEXT (JSON) | Расширения: priority, assignee, deadline и т.д. |  
| `created` | INTEGER | Unix timestamp создания |  
| `updated` | INTEGER | Unix timestamp последнего изменения (обновляется при добавлении сообщения) |  
| `archived` | INTEGER | 0 = активен, 1 = в архиве |  
  
### `talk_messages` — сообщения / комментарии  
  
| Поле | Тип | Описание |  
|---|---|---|  
| `id` | INTEGER PK | Внутренний идентификатор |  
| `post_id` | INTEGER FK | Ссылка на пост (CASCADE DELETE) |  
| `text` | TEXT | Текст сообщения |  
| `author` | TEXT | Автор: email, логин или имя |  
| `files` | TEXT (JSON) | Прикреплённые файлы |  
| `tags` | TEXT (JSON) | Метки (`system`, `internal` и т.д.) |  
| `meta` | TEXT (JSON) | Расширения: reply_to, is_pinned и т.д. |  
| `created` | INTEGER | Unix timestamp создания |  
| `updated` | INTEGER | Unix timestamp последнего редактирования |  
| `archived` | INTEGER | 0 = активно, 1 = скрыто (мягкое удаление) |  
  
---  
  
## Иерархия объектов  
  
```  
Talk  
 └── blog(string $name)  →  BlogContext  
      ├── create()  
      ├── select()  
      ├── update()  
      ├── delete()  
      ├── archive()  
      └── post(?string $name)  →  PostContext  
           ├── create()  
           ├── select()  
           ├── update()  
           ├── delete()  
           ├── archive()  
           └── message(?int $id)  →  MessageContext  
                ├── create()  
                ├── select()  
                ├── update()  
                ├── delete()  
                ├── archive()  
                └── slice(int $since)  
```  
  
---  
  
## API — Blog  
  
### `blog(string $name): BlogContext`  
  
Входная точка. Возвращает контекст блога с указанным slug.  
  
```php  
$APP->talk->blog('support')  
```  
  
### `create(array $data = []): self`  
  
Создаёт блог. Поле `name` берётся из slug, переданного в `blog()`.  
  
```php  
$APP->talk->blog('support')->create([  
    'title' => 'Техническая поддержка',  
    'tags'  => ['support', 'public'],  
]);  
```  
  
### `select(...$where): array`  
  
Возвращает данные блога. Поддерживает дополнительные условия фильтрации.  
  
```php  
$blog = $APP->talk->blog('support')->select();  
// [['id' => 1, 'name' => 'support', 'title' => 'Техническая поддержка', ...]]  
```  
  
### `update(array $data): self`  
  
Обновляет поля блога. `updated` проставляется автоматически.  
  
```php  
$APP->talk->blog('support')->update(['title' => 'Поддержка клиентов']);  
```  
  
### `delete(): self`  
  
Удаляет блог и все его посты и сообщения (CASCADE).  
  
```php  
$APP->talk->blog('old-channel')->delete();  
```  
  
### `archive(bool $state = true): self`  
  
Переводит блог в архив (или обратно).  
  
```php  
$APP->talk->blog('old-channel')->archive();       // архивировать  
$APP->talk->blog('old-channel')->archive(false);  // разархивировать  
```  
  
### `post(?string $name = null): PostContext`  
  
Переходит в контекст постов. Если `$name` не указан — контекст всех постов блога.  
  
```php  
$APP->talk->blog('support')->post()              // все посты  
$APP->talk->blog('support')->post('ticket-123')  // конкретный пост  
```  
  
---  
  
## API — Post  
  
### `create(array $data = []): self`  
  
Создаёт пост. Требует указания имени в `post()`. Статус по умолчанию — `open`.  
  
```php  
$APP->talk->blog('support')->post('ticket-' . uniqid())->create([  
    'title'  => 'Не работает авторизация',  
    'author' => 'user@example.com',  
    'status' => 'open',  
    'files'  => ['/uploads/screenshot.png'],  
    'meta'   => ['priority' => 'high', 'browser' => 'Chrome 124'],  
]);  
```  
  
### `select(...$where): array`  
  
Возвращает посты. Если `post()` вызван без имени — возвращает все посты блога. Поддерживает дополнительные условия.  
  
```php  
// Все посты блога  
$posts = $APP->talk->blog('support')->post()->select();  
  
// Только открытые  
$posts = $APP->talk->blog('support')->post()->select(['status' => 'open']);  
  
// Только не архивные  
$posts = $APP->talk->blog('support')->post()->select(['archived' => 0]);  
  
// Конкретный пост  
$post = $APP->talk->blog('support')->post('ticket-abc123')->select();  
```  
  
### `update(array $data): self`  
  
Обновляет поля поста. `updated` проставляется автоматически.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->update([  
    'status' => 'in_progress',  
    'meta'   => ['assignee' => 'admin@example.com'],  
]);  
```  
  
### `delete(): self`  
  
Удаляет пост и все его сообщения (CASCADE).  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->delete();  
```  
  
### `archive(bool $state = true): self`  
  
Переводит пост в архив (закрывает обращение).  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->archive();       // закрыть  
$APP->talk->blog('support')->post('ticket-abc123')->archive(false);  // переоткрыть  
```  
  
### `message(?int $id = null): MessageContext`  
  
Переходит в контекст сообщений. Если `$id` не указан — контекст всех сообщений поста.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->message()    // все сообщения  
$APP->talk->blog('support')->post('ticket-abc123')->message(42)  // конкретное сообщение  
```  
  
---  
  
## API — Message  
  
### `create(array $data): self`  
  
Создаёт новое сообщение. Всегда вызывается без ID (`message()`). Автоматически обновляет `updated` у родительского поста.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->message()->create([  
    'text'   => 'Здравствуйте! Опишите проблему подробнее.',  
    'author' => 'operator@example.com',  
]);  
```  
  
### `select(...$where): array`  
  
Возвращает сообщения. Если `message()` вызван с ID — возвращает только это сообщение.  
  
```php  
// Все сообщения поста  
$messages = $APP->talk->blog('support')->post('ticket-abc123')->message()->select();  
  
// Только не архивные  
$messages = $APP->talk->blog('support')->post('ticket-abc123')->message()->select(['archived' => 0]);  
  
// Конкретное сообщение  
$msg = $APP->talk->blog('support')->post('ticket-abc123')->message(42)->select();  
```  
  
### `update(array $data): self`  
  
Обновляет сообщение. Требует ID в `message(int $id)`. `updated` проставляется автоматически.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->message(42)->update([  
    'text' => 'Исправленный текст сообщения',  
]);  
```  
  
### `delete(): self`  
  
Удаляет сообщение. Требует ID.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->message(42)->delete();  
```  
  
### `archive(bool $state = true): self`  
  
Мягкое удаление сообщения (скрытие без потери истории). Требует ID.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->message(42)->archive();  
```  
  
### `slice(int $since): array`  
  
Возвращает сообщения, созданные **после** указанного Unix timestamp. Используется для polling.  
  
```php  
$newMessages = $APP->talk->blog('support')->post('ticket-abc123')->message()->slice($lastCheck);  
```  
  
---  
  
## Фильтрация через select()  
  
Метод `select()` принимает произвольное количество условий в формате, совместимом с методом `wheres()` ORM.  
  
Каждое условие — это массив аргументов для `where()`:  
  
```php  
// Простое равенство (ключ => значение)  
->select(['status' => 'open'])  
  
// Несколько условий  
->select(['status' => 'open'], ['archived' => 0])  
  
// Условие с оператором  
->select(['created > ?', 1700000000])  
  
// Комбинация  
->select(['archived' => 0], ['created > ?', strtotime('-7 days')])  
```  
  
---  
  
## JSON-поля: files, tags, meta  
  
Поля `files`, `tags`, `meta` автоматически кодируются при записи и декодируются при чтении.  
  
**Запись** — передавайте PHP-массивы:  
  
```php  
->create([  
    'files' => ['/uploads/screenshot.png', '/uploads/log.txt'],  
    'tags'  => ['bug', 'urgent'],  
    'meta'  => ['priority' => 'high', 'browser' => 'Chrome 124'],  
])  
```  
  
**Чтение** — получаете PHP-массивы:  
  
```php  
$post = $APP->talk->blog('support')->post('ticket-abc123')->select()[0];  
  
$post['files'];  // ['/uploads/screenshot.png', '/uploads/log.txt']  
$post['tags'];   // ['bug', 'urgent']  
$post['meta'];   // ['priority' => 'high', 'browser' => 'Chrome 124']  
```  
  
Поле `meta` удобно для хранения произвольных атрибутов без изменения схемы БД:  
  
```php  
// Тикет поддержки  
'meta' => ['priority' => 'high', 'assignee' => 'admin@example.com', 'deadline' => '2025-06-01']  
  
// Заявка с сайта  
'meta' => ['phone' => '+7 999 123-45-67', 'source' => 'landing-page', 'utm' => 'google']  
  
// Сообщение в чате  
'meta' => ['reply_to' => 15, 'is_pinned' => true]  
```  
  
---  
  
## Polling — получение новых сообщений  
  
Метод `slice(int $since)` возвращает только сообщения, созданные после указанного timestamp. Это основа для простого polling без WebSocket.  
  
**PHP (контроллер):**  
  
```php  
// Клиент передаёт timestamp последнего известного сообщения  
$since = (int) $_GET['since'];  
$messages = $APP->talk->blog('support')->post('ticket-abc123')->message()->slice($since);  
  
echo json_encode($messages);  
```  
  
**JavaScript (клиент):**  
  
```javascript  
let lastCheck = Math.floor(Date.now() / 1000);  
  
setInterval(function() {  
    fetch('/api/messages?since=' + lastCheck)  
        .then(r => r.json())  
        .then(messages => {  
            if (messages.length) {  
                messages.forEach(msg => renderMessage(msg));  
                lastCheck = messages[messages.length - 1].created;  
            }  
        });  
}, 3000); // проверять каждые 3 секунды  
```  
  
---  
  
## Примеры по сценариям  
  
### Блог / статьи  
  
```php  
// Создать раздел блога  
$APP->talk->blog('company-blog')->create(['title' => 'Блог компании']);  
  
// Опубликовать статью  
$APP->talk->blog('company-blog')->post('release-2-0')->create([  
    'title'  => 'Релиз версии 2.0',  
    'author' => 'editor@example.com',  
    'status' => 'published',  
    'tags'   => ['release', 'news'],  
]);  
  
// Добавить комментарий к статье  
$APP->talk->blog('company-blog')->post('release-2-0')->message()->create([  
    'text'   => 'Отличный релиз, спасибо!',  
    'author' => 'reader@example.com',  
]);  
  
// Получить все опубликованные статьи  
$articles = $APP->talk->blog('company-blog')->post()->select(['status' => 'published', 'archived' => 0]);  
  
// Получить комментарии к статье  
$comments = $APP->talk->blog('company-blog')->post('release-2-0')->message()->select(['archived' => 0]);  
```  
  
---  
  
### Система поддержки (тикеты)  
  
```php  
// Создать канал поддержки  
$APP->talk->blog('support')->create(['title' => 'Техническая поддержка']);  
  
// Пользователь создаёт обращение  
$ticketSlug = 'ticket-' . uniqid();  
$APP->talk->blog('support')->post($ticketSlug)->create([  
    'title'  => 'Не работает авторизация через Google',  
    'author' => 'user@example.com',  
    'status' => 'open',  
    'files'  => ['/uploads/error-screenshot.png'],  
    'meta'   => ['browser' => 'Firefox 125', 'os' => 'Windows 11'],  
]);  
  
// Оператор отвечает  
$APP->talk->blog('support')->post($ticketSlug)->message()->create([  
    'text'   => 'Здравствуйте! Попробуйте очистить кэш браузера.',  
    'author' => 'support@example.com',  
    'tags'   => ['operator-reply'],  
]);  
  
// Пользователь отвечает  
$APP->talk->blog('support')->post($ticketSlug)->message()->create([  
    'text'   => 'Не помогло, проблема осталась.',  
    'author' => 'user@example.com',  
]);  
  
// Оператор берёт тикет в работу  
$APP->talk->blog('support')->post($ticketSlug)->update([  
    'status' => 'in_progress',  
    'meta'   => ['assignee' => 'senior@example.com'],  
]);  
  
// Закрыть тикет  
$APP->talk->blog('support')->post($ticketSlug)->update(['status' => 'resolved']);  
$APP->talk->blog('support')->post($ticketSlug)->archive();  
  
// Список открытых тикетов  
$open = $APP->talk->blog('support')->post()->select(['status' => 'open', 'archived' => 0]);  
  
// Список тикетов в работе  
$inProgress = $APP->talk->blog('support')->post()->select(['status' => 'in_progress']);  
```  
  
---  
  
### Заявки с сайта (лиды)  
  
```php  
// Создать канал для заявок  
$APP->talk->blog('leads')->create(['title' => 'Заявки с сайта']);  
  
// Новая заявка от посетителя  
$leadSlug = 'lead-' . uniqid();  
$APP->talk->blog('leads')->post($leadSlug)->create([  
    'title'  => 'Заявка на обратный звонок',  
    'author' => 'Иван Петров',  
    'status' => 'new',  
    'meta'   => [  
        'phone'  => '+7 999 123-45-67',  
        'source' => 'landing-page',  
        'utm'    => 'google-cpc',  
        'time'   => 'после 18:00',  
    ],  
]);  
  
// Менеджер оставляет внутреннюю заметку  
$APP->talk->blog('leads')->post($leadSlug)->message()->create([  
    'text'   => 'Позвонил, договорились на встречу 15 мая.',  
    'author' => 'manager@example.com',  
    'tags'   => ['internal'],  
]);  
  
// Закрыть заявку как обработанную  
$APP->talk->blog('leads')->post($leadSlug)->update(['status' => 'closed']);  
$APP->talk->blog('leads')->post($leadSlug)->archive();  
  
// Все новые заявки  
$newLeads = $APP->talk->blog('leads')->post()->select(['status' => 'new', 'archived' => 0]);  
```  
  
---  
  
### Рабочий чат (каналы)  
  
```php  
// Создать каналы  
$APP->talk->blog('general')->create(['title' => 'Общий']);  
$APP->talk->blog('dev')->create(['title' => 'Разработка']);  
$APP->talk->blog('design')->create(['title' => 'Дизайн']);  
  
// Создать тред в канале  
$APP->talk->blog('dev')->post('sprint-42')->create([  
    'title'  => 'Спринт 42 — обсуждение',  
    'author' => 'lead@example.com',  
    'status' => 'open',  
]);  
  
// Отправить сообщение  
$APP->talk->blog('dev')->post('sprint-42')->message()->create([  
    'text'   => 'Задачи на спринт загружены в трекер.',  
    'author' => 'lead@example.com',  
]);  
  
// Ответить с прикреплённым файлом  
$APP->talk->blog('dev')->post('sprint-42')->message()->create([  
    'text'   => 'Добавил схему архитектуры.',  
    'author' => 'dev@example.com',  
    'files'  => ['/uploads/architecture-v2.png'],  
]);  
  
// Отредактировать своё сообщение  
$APP->talk->blog('dev')->post('sprint-42')->message(17)->update([  
    'text' => 'Добавил схему архитектуры (обновлённая версия).',  
]);  
  
// Получить новые сообщения (polling)  
$new = $APP->talk->blog('dev')->post('sprint-42')->message()->slice($lastCheck);  
  
// Закрыть тред по завершении спринта  
$APP->talk->blog('dev')->post('sprint-42')->archive();  
```  
  
---  
  
### Комментарии к товарам / задачам  
  
```php  
// Комментарии к товару (blog = 'products', post = slug товара)  
$APP->talk->blog('products')->post('product-' . $productId)->create([  
    'title' => 'Комментарии к товару #' . $productId,  
]);  
  
$APP->talk->blog('products')->post('product-' . $productId)->message()->create([  
    'text'   => 'Отличное качество, рекомендую!',  
    'author' => 'buyer@example.com',  
    'meta'   => ['rating' => 5],  
]);  
  
// Комментарии к задаче в трекере  
$APP->talk->blog('tasks')->post('task-' . $taskId)->message()->create([  
    'text'   => 'Взял в работу.',  
    'author' => 'dev@example.com',  
    'tags'   => ['status-change'],  
]);  
```  
  
---  
  
### Уведомления и системные сообщения  
  
```php  
// Системное сообщение (смена статуса, автоматическое уведомление)  
$APP->talk->blog('support')->post($ticketSlug)->message()->create([  
    'text'   => 'Статус изменён: open → in_progress',  
    'author' => 'system',  
    'tags'   => ['system'],  
    'meta'   => ['event' => 'status_change', 'from' => 'open', 'to' => 'in_progress'],  
]);  
  
// Скрыть системные сообщения при отображении  
$userMessages = $APP->talk->blog('support')->post($ticketSlug)->message()->select(['archived' => 0]);  
// Фильтрация системных — на уровне шаблона по $msg['tags']  
```  
  
---  
  
## Именование slug  
  
Slug (`name`) — строковый идентификатор блога или поста. Должен быть уникальным в пределах родительского блога.  
  
| Сценарий | Пример slug |  
|---|---|  
| Канал поддержки | `support`, `billing`, `technical` |  
| Канал чата | `general`, `dev`, `design`, `random` |  
| Тикет | `ticket-` + `uniqid()` |  
| Заявка с сайта | `lead-` + `uniqid()` |  
| Статья блога | `release-2-0`, `how-to-install` |  
| Товар | `product-` + `$product['id']` |  
| Задача | `task-` + `$task['id']` |  
  
Для динамически создаваемых сущностей (тикеты, заявки) используйте `uniqid()` или ID из внешней системы.