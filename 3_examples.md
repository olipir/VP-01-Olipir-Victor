\## Пример 1. Интернет‑магазин



\*\*Где используется:\*\* в онлайн‑торговле, чтобы хранить товары, заказы, клиентов и остатки на складе.



\*\*Основные таблицы:\*\*



\- `users` (пользователи/клиенты): `id`, `email`, `password\\\_hash`, `phone`, `created\\\_at`.

\- `products` (товары): `id`, `name`, `description`, `price`, `stock\\\_quantity`, `category\\\_id`.

\- `categories` (категории): `id`, `name`, `parent\\\_category\\\_id` (для вложенности).

\- `orders` (заказы): `id`, `user\\\_id`, `status`, `total\\\_amount`, `created\\\_at`.

\- `order\\\_items` (позиции в заказе): `id`, `order\\\_id`, `product\\\_id`, `quantity`, `price\\\_at\\\_moment`.



\*\*Связи:\*\*



\- `users` — `orders`: один ко многим (один пользователь делает много заказов).

\- `categories` — `products`: один ко многим (в одной категории много товаров).

\- `orders` — `order\\\_items`: один ко многим (в одном заказе несколько позиций).

\- `products` — `order\\\_items`: один ко многим (товар может встречаться во многих заказах).





\## Пример 2. Поликлиника / система электронных медкарт



\*\*Где используется:\*\* для хранения данных о пациентах, приёмах, диагнозах, назначениях и анализах.



\*\*Основные таблицы:\*\*



\- `patients` (пациенты): `id`, `full\\\_name`, `date\\\_of\\\_birth`, `phone`, `passport\\\_data`.

\- `doctors` (врачи): `id`, `full\\\_name`, `specialty`, `department`.

\- `appointments` (приёмы): `id`, `patient\\\_id`, `doctor\\\_id`, `datetime`, `status` (подтверждён/отменён).

\- `diagnoses` (диагнозы): `id`, `appointment\\\_id`, `icd\\\_code`, `description`.

\- `prescriptions` (назначения): `id`, `appointment\\\_id`, `medication\\\_name`, `dosage`, `instructions`.



\*\*Связи:\*\*



\- `patients` — `appointments`: один ко многим.

\- `doctors` — `appointments`: один ко многим.

\- `appointments` — `diagnoses`: один ко многим (на одном приёме могут поставить несколько диагнозов).

\- `appointments` — `prescriptions`: один ко многим (несколько назначений за приём).



\## Пример 3. Сообщество ВКонтакте (с админ‑панелью)



\*\*Где используется:\*\* внутри CMS/админки сообщества, чтобы управлять постами, альбомами, обсуждениями и правами модераторов. Это близко к твоим вопросам про сообщества ВК, обложки и админ‑панели.



\*\*Основные таблицы:\*\*



\- `users` (участники/модераторы): `id`, `vk\\\_id`, `role` (user/moderator/admin), `joined\\\_at`.

\- `posts` (посты): `id`, `author\\\_id`, `content`, `published\\\_at`, `status` (черновик/опубликован), `cover\\\_image\\\_url`.

\- `albums` (альбомы): `id`, `name`, `description`, `cover\\\_photo\\\_url`, `owner\\\_id`.

\- `photos` (фотографии): `id`, `album\\\_id`, `file\\\_path`, `caption`, `upload\\\_date`.

\- `discussions` (обсуждения): `id`, `title`, `category`, `is\\\_closed`.

\- `discussion\\\_comments` (комментарии): `id`, `discussion\\\_id`, `user\\\_id`, `text`, `created\\\_at`.



\*\*Связи:\*\*



\- `users` — `posts`: один ко многим (автор пишет много постов).

\- `albums` — `photos`: один ко многим (в альбоме много фото).

\- `discussions` — `discussion\\\_comments`: один ко многим.

\- `users` — `discussion\\\_comments`: один ко многим (пользователь оставляет много комментариев).

\- `users` — `albums`: один ко многим (владелец может создать несколько альбомов).

