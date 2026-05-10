# Talk — иерархический фасад для сообщений  
  
`Talk` — универсальный фасад для организации иерархических сообщений по схеме **blog → post → message**. Подходит для блогов, систем поддержки, заявок с сайта, рабочих чатов, комментариев к задачам и любых других сценариев, где нужна структура «канал → тема → сообщения».  
  
---  
  
## Содержание  
  
- [Установка и конфигурация](#установка-и-конфигурация)  
- [Схема базы данных](#схема-базы-данных)  
- [Иерархия объектов](#иерархия-объектов)  
- [API — Blog](#api--blog)  
- [API — Post](#api--post)  
- [API — Message](#api--message)  
- [Расширенная фильтрация select()](#расширенная-фильтрация-select)  
- [Примеры использования](#примеры-использования)  
  - [Блог со статьями](#блог-со-статьями)  
  - [Система поддержки (тикеты)](#система-поддержки-тикеты)  
  - [Заявки с сайта (лиды)](#заявки-с-сайта-лиды)  
  - [Рабочий чат](#рабочий-чат)  
  - [Комментарии к товарам](#комментарии-к-товарам)  
- [Polling — получение новых сообщений](#polling--получение-новых-сообщений)  
- [Архивирование и мягкое удаление](#архивирование-и-мягкое-удаление)  
- [Поля meta и tags](#поля-meta-и-tags)  
- [Именование slug](#именование-slug)  
  
---  
  
## Установка и конфигурация  
  
Фасад подключается автоматически через систему фасадов фреймворка. Конфигурация в `engine/facades/talk.ini`:  
  
```ini  
[db]  
name = "review"         ; имя подключения к БД  
  
[table]  
blogs    = "talk_blogs"  
posts    = "talk_posts"  
messages = "talk_messages"  
```  
  
Таблицы создаются автоматически при первом обращении к фасаду.  
  
Доступ в коде:  
  
```php  
$APP->talk->blog('channel-name')->...  
```  
  
---  
  
## Схема базы данных  
  
```  
talk_blogs  
├── id        INTEGER PK AUTOINCREMENT  
├── name      TEXT UNIQUE NOT NULL     — slug-идентификатор  
├── title     TEXT                     — человекочитаемое название  
├── tags      TEXT                     — JSON-массив меток  
├── meta      TEXT                     — JSON-объект расширений  
├── created   INTEGER                  — Unix timestamp создания  
├── updated   INTEGER                  — Unix timestamp последнего изменения  
└── archived  INTEGER                  — 0 = активен, 1 = в архиве  
  
talk_posts  
├── id        INTEGER PK AUTOINCREMENT  
├── blog_id   INTEGER FK → talk_blogs(id) ON DELETE CASCADE  
├── name      TEXT NOT NULL            — slug поста (уникален в пределах блога)  
├── title     TEXT                     — заголовок  
├── author    TEXT                     — автор (email, логин, имя)  
├── status    TEXT                     — статус: 'open', 'in_progress', 'closed', 'resolved'  
├── files     TEXT                     — JSON-массив путей к файлам  
├── tags      TEXT                     — JSON-массив меток  
├── meta      TEXT                     — JSON-объект расширений  
├── created   INTEGER                  — Unix timestamp создания  
├── updated   INTEGER                  — Unix timestamp последнего изменения (обновляется при добавлении сообщения)  
├── archived  INTEGER                  — 0 = активен, 1 = в архиве  
└── UNIQUE(blog_id, name)  
  
talk_messages  
├── id        INTEGER PK AUTOINCREMENT  
├── post_id   INTEGER FK → talk_posts(id) ON DELETE CASCADE  
├── text      TEXT                     — текст сообщения  
├── author    TEXT                     — автор  
├── files     TEXT                     — JSON-массив путей к файлам  
├── tags      TEXT                     — JSON-массив меток  
├── meta      TEXT                     — JSON-объект расширений  
├── created   INTEGER                  — Unix timestamp создания  
├── updated   INTEGER                  — Unix timestamp последнего редактирования  
└── archived  INTEGER                  — 0 = активно, 1 = скрыто (мягкое удаление)  
```  
  
> `ON DELETE CASCADE` — удаление блога автоматически удаляет все его посты и сообщения на уровне БД.  
  
---  
  
## Иерархия объектов  
  
```  
Talk  
 └── blog(string $name): BlogContext  
      ├── create(array $data): self  
      ├── select(...$where): array  
      ├── update(array $data): self  
      ├── delete(): self  
      ├── archive(bool $state): self  
      └── post(?string $name): PostContext  
           ├── create(array $data): self  
           ├── select(...$where): array       ← если $name = null, вернёт все посты блога  
           ├── update(array $data): self  
           ├── delete(): self  
           ├── archive(bool $state): self  
           └── message(): MessageContext  
                ├── create(array $data): self  
                ├── select(...$where): array  
                ├── update(int $id, array $data): self  
                ├── delete(int $id): self  
                ├── archive(int $id, bool $state): self  
                └── slice(int $since): array  
```  
  
---  
  
## API — Blog  
  
### `blog(string $name): BlogContext`  
  
Входная точка. Возвращает контекст блога по его slug.  
  
```php  
$blog = $APP->talk->blog('support');  
```  
  
### `create(array $data = []): self`  
  
Создаёт блог. Поля `created` и `updated` проставляются автоматически.  
  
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
// → [['id' => 1, 'name' => 'support', 'title' => '...', ...]]  
```  
  
### `update(array $data): self`  
  
Обновляет поля блога. `updated` проставляется автоматически.  
  
```php  
$APP->talk->blog('support')->update(['title' => 'Служба поддержки']);  
```  
  
### `delete(): self`  
  
Удаляет блог и все его посты и сообщения (CASCADE).  
  
```php  
$APP->talk->blog('old-blog')->delete();  
```  
  
### `archive(bool $state = true): self`  
  
Переводит блог в архив (`archived = 1`) или восстанавливает (`archived = 0`).  
  
```php  
$APP->talk->blog('old-channel')->archive();        // архивировать  
$APP->talk->blog('old-channel')->archive(false);   // восстановить  
```  
  
---  
  
## API — Post  
  
### `post(?string $name = null): PostContext`  
  
Возвращает контекст поста. Если `$name = null` — контекст без конкретного поста (только для `select()`).  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')  // конкретный пост  
$APP->talk->blog('support')->post()                 // все посты блога  
```  
  
### `create(array $data = []): self`  
  
Создаёт пост. Требует имени поста. `status` по умолчанию `'open'`.  
  
```php  
$APP->talk->blog('support')->post('ticket-' . uniqid())->create([  
    'title'  => 'Не работает авторизация',  
    'author' => 'user@example.com',  
    'status' => 'open',  
    'files'  => ['/uploads/screenshot.png'],  
    'tags'   => ['auth', 'urgent'],  
]);  
```  
  
### `select(...$where): array`  
  
Если пост задан — возвращает его данные. Если нет — возвращает все посты блога.  
  
```php  
// Конкретный пост  
$post = $APP->talk->blog('support')->post('ticket-abc123')->select();  
  
// Все посты блога  
$posts = $APP->talk->blog('support')->post()->select();  
  
// Только открытые  
$open = $APP->talk->blog('support')->post()->select(['status' => 'open']);  
  
// Открытые и не архивные  
$active = $APP->talk->blog('support')->post()->select(  
    ['status' => 'open'],  
    ['archived' => 0]  
);  
```  
  
### `update(array $data): self`  
  
Обновляет поля поста. Требует имени поста. `updated` проставляется автоматически.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->update([  
    'status' => 'resolved',  
]);  
```  
  
### `delete(): self`  
  
Удаляет пост и все его сообщения (CASCADE). Требует имени поста.  
  
### `archive(bool $state = true): self`  
  
Переводит пост в архив или восстанавливает.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->archive();       // закрыть  
$APP->talk->blog('support')->post('ticket-abc123')->archive(false);  // переоткрыть  
```  
  
### `message(): MessageContext`  
  
Возвращает контекст сообщений поста. Требует имени поста.  
  
---  
  
## API — Message  
  
### `create(array $data): self`  
  
Добавляет сообщение. Автоматически обновляет поле `updated` у родительского поста.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->message()->create([  
    'text'   => 'Проблема воспроизводится на версии 2.1',  
    'author' => 'operator@company.com',  
    'files'  => ['/uploads/log.txt'],  
]);  
```  
  
### `select(...$where): array`  
  
Возвращает сообщения поста. Поддерживает дополнительные условия.  
  
```php  
// Все сообщения  
$messages = $APP->talk->blog('support')->post('ticket-abc123')->message()->select();  
  
// Только активные (не скрытые)  
$messages = $APP->talk->blog('support')->post('ticket-abc123')->message()->select(  
    ['archived' => 0]  
);  
  
// Сообщения конкретного автора  
$messages = $APP->talk->blog('support')->post('ticket-abc123')->message()->select(  
    ['author' => 'operator@company.com']  
);  
```  
  
### `update(int $id, array $data): self`  
  
Обновляет сообщение по ID. `updated` проставляется автоматически.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->message()->update(42, [  
    'text' => 'Исправленный текст сообщения',  
]);  
```  
  
### `delete(int $id): self`  
  
Физически удаляет сообщение по ID.  
  
### `archive(int $id, bool $state = true): self`  
  
Мягкое удаление — скрывает сообщение без физического удаления из БД.  
  
```php  
$APP->talk->blog('support')->post('ticket-abc123')->message()->archive(42);       // скрыть  
$APP->talk->blog('support')->post('ticket-abc123')->message()->archive(42, false); // показать  
```  
  
### `slice(int $since): array`  
  
Возвращает сообщения, созданные **после** указанного Unix timestamp. Используется для polling.  
  
```php  
$newMessages = $APP->talk->blog('general')->post('main')->message()->slice($lastCheck);  
```  
  
---  
  
## Расширенная фильтрация select()  
  
Все три метода `select()` принимают variadic-аргументы, каждый из которых передаётся в `wheres()` ORM. Каждый аргумент — это массив параметров для одного условия `where()`.  
  
```php  
// Простое условие по полю  
->select(['status' => 'open'])  
  
// Несколько условий (AND)  
->select(['status' => 'open'], ['archived' => 0])  
  
// Условие с оператором  
->select(['created > ?', 1700000000])  
  
// Комбинация  
->select(['archived' => 0], ['created > ?', strtotime('-7 days')])  
```  
  
---  
  
## Примеры использования  
  
### Блог со статьями  
  
```php  
// Создать раздел блога  
$APP->talk->blog('company-blog')->create([  
    'title' => 'Блог компании',  
    'tags'  => ['news', 'public'],  
]);  
  
// Опубликовать статью  
$APP->talk->blog('company-blog')->post('release-2-0')->create([  
    'title'  => 'Релиз версии 2.0',  
    'author' => 'editor@company.com',  
    'status' => 'published',  
    'tags'   => ['release', 'news'],  
    'meta'   => ['reading_time' => 5, 'cover' => '/img/release.jpg'],  
]);  
  
// Добавить комментарий читателя  
$APP->talk->blog('company-blog')->post('release-2-0')->message()->create([  
    'text'   => 'Отличный релиз, ждали давно!',  
    'author' => 'reader@example.com',  
]);  
  
// Получить все опубликованные статьи  
$articles = $APP->talk->blog('company-blog')->post()->select(['status' => 'published']);  
  
// Получить комментарии к статье  
$comments = $APP->talk->blog('company-blog')->post('release-2-0')->message()->select(  
    ['archived' => 0]  
);  
```  
  
---  
  
### Система поддержки (тикеты)  
  
```php  
// Создать канал поддержки (один раз)  
$APP->talk->blog('support')->create(['title' => 'Техническая поддержка']);  
  
// Пользователь создаёт обращение  
$ticketSlug = 'ticket-' . uniqid();  
$APP->talk->blog('support')->post($ticketSlug)->create([  
    'title'  => 'Ошибка при оплате заказа #4521',  
    'author' => 'client@example.com',  
    'status' => 'open',  
    'files'  => ['/uploads/screenshot-error.png'],  
    'tags'   => ['payment', 'urgent'],  
]);  
  
// Первое сообщение от пользователя  
$APP->talk->blog('support')->post($ticketSlug)->message()->create([  
    'text'   => 'При нажатии "Оплатить" страница выдаёт ошибку 500.',  
    'author' => 'client@example.com',  
    'files'  => ['/uploads/console-log.txt'],  
]);  
  
// Оператор берёт тикет в работу  
$APP->talk->blog('support')->post($ticketSlug)->update(['status' => 'in_progress']);  
  
// Оператор отвечает  
$APP->talk->blog('support')->post($ticketSlug)->message()->create([  
    'text'   => 'Добрый день! Уже разбираемся, ответим в течение часа.',  
    'author' => 'operator@company.com',  
    'tags'   => ['operator-reply'],  
]);  
  
// Закрыть тикет  
$APP->talk->blog('support')->post($ticketSlug)->update(['status' => 'resolved']);  
$APP->talk->blog('support')->post($ticketSlug)->archive();  
  
// Список открытых тикетов  
$open = $APP->talk->blog('support')->post()->select(  
    ['status' => 'open'],  
    ['archived' => 0]  
);  
  
// Список тикетов в работе, отсортированных по дате (через ORM напрямую)  
$inProgress = $APP->talk->blog('support')->post()->select(['status' => 'in_progress']);  
```  
  
---  
  
### Заявки с сайта (лиды)  
  
```php  
// Канал для заявок (один раз)  
$APP->talk->blog('leads')->create(['title' => 'Заявки с сайта']);  
  
// Новая заявка от посетителя  
$leadSlug = 'lead-' . uniqid();  
$APP->talk->blog('leads')->post($leadSlug)->create([  
    'title'  => 'Заявка на обратный звонок',  
    'author' => '+7 (999) 123-45-67',  
    'status' => 'new',  
    'meta'   => [  
        'phone'  => '+79991234567',  
        'name'   => 'Иван Петров',  
        'source' => 'landing-page-july',  
        'utm'    => 'google_cpc',  
    ],  
]);  
  
// Менеджер оставляет заметку  
$APP->talk->blog('leads')->post($leadSlug)->message()->create([  
    'text'   => 'Позвонил, договорились на встречу 15 июля в 14:00',  
    'author' => 'manager@company.com',  
    'tags'   => ['internal'],  
]);  
  
// Закрыть заявку как успешную  
$APP->talk->blog('leads')->post($leadSlug)->update([  
    'status' => 'converted',  
    'meta'   => ['deal_id' => 'CRM-8821'],  
]);  
$APP->talk->blog('leads')->post($leadSlug)->archive();  
  
// Все новые заявки  
$newLeads = $APP->talk->blog('leads')->post()->select(['status' => 'new']);  
  
// Заявки за последние 24 часа  
$recent = $APP->talk->blog('leads')->post()->select(  
    ['created > ?', time() - 86400],  
    ['archived' => 0]  
);  
```  
  
---  
  
### Рабочий чат  
  
```php  
// Создать каналы  
$APP->talk->blog('workspace')->create(['title' => 'Рабочее пространство']);  
  
foreach (['general', 'dev', 'design', 'random'] as $channel) {  
    $APP->talk->blog('workspace')->post($channel)->create([  
        'title'  => '#' . $channel,  
        'status' => 'open',  
    ]);  
}  
  
// Отправить сообщение в канал  
$APP->talk->blog('workspace')->post('general')->message()->create([  
    'text'   => 'Всем привет! Сегодня в 15:00 созвон.',  
    'author' => 'ceo@company.com',  
]);  
  
// Отправить файл  
$APP->talk->blog('workspace')->post('dev')->message()->create([  
    'text'   => 'Обновил схему БД',  
    'author' => 'dev@company.com',  
    'files'  => ['/uploads/schema-v2.pdf'],  
]);  
  
// Получить последние сообщения канала  
$messages = $APP->talk->blog('workspace')->post('general')->message()->select(  
    ['archived' => 0]  
);  
  
// Polling — новые сообщения с момента последней проверки  
$lastCheck = $_SESSION['last_check'] ?? (time() - 60);  
$new = $APP->talk->blog('workspace')->post('general')->message()->slice($lastCheck);  
$_SESSION['last_check'] = time();  
  
// Скрыть сообщение (мягкое удаление)  
$APP->talk->blog('workspace')->post('general')->message()->archive(99);  
```  
  
---  
  
### Комментарии к товарам  
  
```php  
// Один блог на весь каталог товаров  
$APP->talk->blog('product-reviews')->create(['title' => 'Отзывы о товарах']);  
  
// Пост = страница товара (slug = ID или артикул товара)  
$productSlug = 'product-' . $product['id'];  
  
// Создать "тему" для товара при первом отзыве  
$APP->talk->blog('product-reviews')->post($productSlug)->create([  
    'title'  => $product['name'],  
    'status' => 'open',  
    'meta'   => ['product_id' => $product['id']],  
]);  
  
// Добавить отзыв  
$APP->talk->blog('product-reviews')->post($productSlug)->message()->create([  
    'text'   => 'Отличный товар, рекомендую!',  
    'author' => 'buyer@example.com',  
    'meta'   => ['rating' => 5],  
    'files'  => ['/uploads/review-photo.jpg'],  
]);  
  
// Получить все отзывы к товару  
$reviews = $APP->talk->blog('product-reviews')->post($productSlug)->message()->select(  
    ['archived' => 0]  
);  
  
// Модератор скрывает спам  
$APP->talk->blog('product-reviews')->post($productSlug)->message()->archive($messageId);  
```  
  
---  
  
## Polling — получение новых сообщений  
  
Метод `slice(int $since)` возвращает сообщения, созданные после указанного Unix timestamp. Это основа для простого long-polling без WebSocket.  
  
```php  
// Клиент запоминает время последней проверки  
$lastCheck = (int) ($_GET['since'] ?? 0);  
  
$new = $APP->talk->blog('workspace')->post('general')->message()->slice($lastCheck);  
  
header('Content-Type: application/json');  
echo json_encode([  
    'messages' => $new,  
    'now'      => time(),  
]);  
```  
  
JS-сторона:  
  
```javascript  
let lastCheck = 0;  
  
setInterval(async () => {  
    const res = await fetch(`/api/messages?since=${lastCheck}`);  
    const data = await res.json();  
    if (data.messages.length) {  
        renderMessages(data.messages);  
    }  
    lastCheck = data.now;  
}, 3000);  
```  
  
---  
  
## Архивирование и мягкое удаление  
  
Все три уровня поддерживают поле `archived`:  
  
| Значение | Смысл |  
|---|---|  
| `0` | Активная запись |  
| `1` | В архиве / скрыта |  
  
Архивирование не удаляет данные — запись остаётся в БД и доступна при явном запросе. Физическое удаление — через `delete()`.  
  
```php  
// Архивировать  
$APP->talk->blog('support')->post('ticket-123')->archive();  
  
// Восстановить из архива  
$APP->talk->blog('support')->post('ticket-123')->archive(false);  
  
// Получить только архивные посты  
$archived = $APP->talk->blog('support')->post()->select(['archived' => 1]);  
  
// Получить все посты (включая архивные) — просто не передавать фильтр  
$all = $APP->talk->blog('support')->post()->select();  
```  
  
---  
  
## Поля meta и tags  
  
### `tags` — JSON-массив строк  
  
Используется для категоризации и фильтрации. Передаётся как PHP-массив, хранится как JSON.  
  
```php  
// Запись  
->create(['tags' => ['urgent', 'payment', 'vip']])  
  
// Чтение — уже декодирован в массив  
$post['tags']; // → ['urgent', 'payment', 'vip']  
```  
  
### `meta` — JSON-объект  
  
Используется для хранения произвольных данных без изменения схемы БД.  
  
```php  
// Запись  
->create(['meta' => [  
    'priority'  => 'high',  
    'assignee'  => 'dev@company.com',  
    'deadline'  => '2025-12-31',  
    'source'    => 'landing-page',  
]])  
  
// Чтение — уже декодирован в массив  
$post['meta']['priority']; // → 'high'  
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