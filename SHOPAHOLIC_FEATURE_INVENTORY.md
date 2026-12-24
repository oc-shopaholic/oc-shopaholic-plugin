# Lovata.Shopaholic 1.33.0 на October CMS 4.4.15: стенд, проверка и найденные проблемы

Дата: 24.12.2026. Источники:
- **код**: репозиторий `oc-shopaholic/oc-shopaholic-plugin`, ветка `claude/loving-davinci-24g1wj`, коммит `33b62ce`;
- **админка**: обход в headless Chromium (Playwright) с реальным созданием записей;
- **фронтенд**: тестовые CMS-страницы с компонентами плагина.

Пометки: **[UI]** — проверено в админке, **[FE]** — проверено рендером на фронтенде, **[код]** — только по чтению кода.

---

## 1. Стенд

| Компонент | Версия / настройка |
|---|---|
| October CMS | **v4.4.15** (последняя на Packagist), Laravel 12.78.0, larajax 3.1.0 |
| PHP | 8.3.6 |
| БД | MariaDB 10.11, база `october` |
| Лицензия проекта | ключ привязан командой `php artisan project:set` |
| Lovata.Toolbox | 2.3.0, клон GitHub `oc-shopaholic/oc-toolbox-plugin` (на Packagist пакета нет). Composer-зависимости `kharanenka/*` поставлены в корневой проект |
| Lovata.Shopaholic | 1.33.0, копия текущего репозитория в `plugins/lovata/shopaholic` |
| Админка | `http://127.0.0.1:8000/admin`, логин `admin`, пароль `Admin12345!` (локальный стенд) |

Как шла установка:
1. Сначала ставил на SQLite. Миграция Shopaholic `update_table_offers_remove_price_field` упала (см. проблему P2), поэтому стенд переведён на MariaDB.
2. Суперпользователя пришлось создать скриптом: в v4 его создаёт мастер первого входа, а `october:migrate` этого не делает.

---

## 2. Описание функциональности

Сводная и детальная опись возможностей плагина вынесена в [FEATURES.md](FEATURES.md).

---

## 3. Найденные проблемы

| # | Серьёзность | Проблема | Как обнаружено |
|---|---|---|---|
| **P1** | **Критично** | **Компоненты `ProductList`, `CategoryList`, `BrandList`, `PromoBlockList`, `CurrencyList` вызывают fatal error на October 4.4.15**: `Cannot make static method Cms\Classes\ComponentBase::make() non static in class Lovata\Shopaholic\Components\ProductList`. Причина: трейт `Larajax\Traits\ViewComponent` (larajax 3.1.0, подключён в `ComponentBase`) объявляет `public static function make(...$config)`, а компоненты объявляют нестатический `make($arElementIDList = null)`. Любая страница с этими компонентами не открывается, то есть витрина каталога неработоспособна. Исправление требует переименовать метод (BC-break для тем, где в Twig вызывается `ProductList.make()`) | [FE] воспроизведено на всех 5 компонентах |
| P2 | Высокая | Миграция `update_table_offers_remove_price_field.php` падает на **SQLite**: индексы `price` и `old_price` не удаляются до `dropColumn`. Установка останавливается на 1.21.x. На MySQL/MariaDB проблемы нет | Воспроизведено при установке |
| P3 | Средняя | `OfferItem::getDiscountPriceValueAttribute()` повторно конвертирует уже сконвертированную разницу цен: при активной валюте, отличной от базовой, `discount_price` неверен | [код] строки 248–261 |
| P4 | Средняя | Сортировка товаров по цене конкретного типа (`price|asc|<code>`) не исключает soft-deleted офферы (в `getByPriceASC/DESC` исключение есть) | [код] |
| P5 | Средняя | Импорт офферов (CSV/XML) обнуляет отрицательный остаток, игнорируя настройку «Allow negative offer quantity» | [код] |
| P6 | Низкая | Промоблоки не скрываются автоматически вне периода дат. Поле `hidden` есть в модели, но отсутствует в форме | [код] + [UI] формы |
| P7 | Низкая | Toolbox: «Number of decimal places» по умолчанию пустое, поэтому цены выводятся без копеек: 999.90 показано как «1000» в списке офферов и на фронте | [UI] + [FE] |
| P8 | Низкая | `PriceType.currency_id` есть в БД, но не выведен в форме; `Price::$fillable` содержит несуществующую колонку `discount_price`; настройка формулы скидки самим плагином не используется | [код] |
| P9 | Низкая | Тесты (14 файлов, 42 метода) не запускаются на October 4: подключают несуществующий `tests/PluginTestCase.php`, `phpunit.xml` в старом формате | [код] + `phpunit --list-suites` |

---

## 4. Артефакты проверки

Скриншоты лежат в `/tmp/claude-0/s/354625925108/scratchpad/shots/`:
- `NN_*.png` — все разделы;
- `e2e_*.png` — сквозной сценарий;
- `f_*.png` — формы с раскрытыми вкладками;
- `report.txt` — структура страниц.

Тестовые CMS-страницы: `themes/demo/pages/shoptest/` на стенде.

---

## 5. Риски и наблюдения по коду (детально)

### 5.1 Миграция `update_table_offers_remove_price_field.php` падает на SQLite — подтверждено
- Колонки `price` и `old_price` в `create_table_offers.php` проиндексированы (`$obTable->index('price')`, `index('old_price')`). В `up()` миграция вызывает `$obTable->dropColumn(['price', 'old_price'])`, но индексы перед этим не удаляет.
- Как проверял: скрипт `/tmp/claude-0/s/354625925108/scratchpad/sqlite_test.php` на Laravel 12.78 из установки October и SQLite 3.45.1, in-memory. Создаётся таблица как в `create_table_offers.php`, затем вызывается `dropColumn`. Результат:
  ```
  dropColumn FAILED: SQLSTATE[HY000]: General error: 1 error in index lovata_shopaholic_offers_price_index after drop column: no such column: price (... SQL: alter table "lovata_shopaholic_offers" drop column "price")
  ```
- Последствие: на SQLite установка останавливается на версии 1.21.0, плагин не доустанавливается. На MySQL проблемы нет: текущая установка на MySQL прошла.
- Возможное исправление (не применялось): перед `dropColumn` вызвать `$obTable->dropIndex(['price']); $obTable->dropIndex(['old_price']);`.
- Для сравнения: `update_table_offers_change_quantity_field.php` (`->change()`) на том же SQLite отработал успешно.

### 5.2 Логические замечания (по чтению кода)
1. **Двойная конвертация валюты скидки в `OfferItem::getDiscountPriceValueAttribute()`.** Значения `price_value` и `old_price_value` уже пересчитаны через `CurrencyHelper::convert()`, а их разность конвертируется ещё раз. Если активная валюта отличается от базовой, `discount_price` получается неверным. Для валюты по умолчанию `convert()` возвращает значение без изменений, и ошибка не проявляется.
2. **Сортировка по цене конкретного типа учитывает удалённые офферы.**
   - В `store/product/SortingListStore::getByPriceTypeASC/DESC` нет условия `whereNull('lovata_shopaholic_offers.deleted_at')`, хотя в `getByPriceASC/DESC` оно есть (исправление v1.22.4 сюда не распространили).
   - В `store/offer/SortingListStore::getByPriceTypeASC/DESC` выборка идёт только по `Price`, без проверки офферов на активность и удаление. На итоговый вывод это влияет слабо: коллекция затем пересекается с активными ID.
3. **Промоблоки: даты не фильтруют показ.** `promoblock/ActiveListStore` выбирает только `PromoBlock::active()`. Поля `date_begin` и `date_end` используются для сортировки и фильтров бэкенда, но промоблок не скрывается автоматически вне периода.
4. **Поле `hidden` у промоблока не выводится в форме.** Колонка, `HiddenField` и методы `hidden()`/`notHidden()` есть, а в `models/promoblock/fields.yaml` поля `hidden` нет. Значение можно задать только из кода или расширения.
5. **`PriceType.currency_id`:** колонка и связь `currency` есть, но поле не в `fillable` и не выводится в форме. Привязка типа цены к валюте в UI не реализована.
6. **`Price::$fillable` содержит `discount_price`**, а в таблице `lovata_shopaholic_prices` такой колонки нет. Сейчас это значение никогда не передаётся при массовом заполнении (скидка вычисляется), так что ошибок нет. Но запись `Price::create([... 'discount_price' => x])` упала бы.
7. **Настройка `formula_calculate_discount_from_price`** есть в форме, но в коде Shopaholic не используется (только расширениями).
8. **Импорт/экспорт:** реализован только импорт, экспорта в CSV нет.
9. **Отрицательный остаток при импорте.** `setQuantityField()` в `ImportOfferModelFromCSV`, `ImportOfferModelFromXML` и `ImportOfferPriceFromXML` всегда обнуляет `quantity < 0`, даже если включена настройка `allow_negative_offer_quantity`. При ручном сохранении модель (`Offer::setQuantityAttribute`) эту настройку учитывает.

### 5.3 Зависимости от необязательных плагинов
- Связи `Tax.country` и `Tax.state` ссылаются на классы RainLab.Location. Без этого плагина они корректно отключаются (`TaxModelHandler`, `ExtendTaxFieldsHandler`), но таблицы связей создаются всегда.
- `CheckTableIntegrity` и `update_table_users_add_currency_field` правят чужие таблицы (`users`, `lovata_buddies_users`), только если они существуют.

### 5.4 Тестовая инфраструктура устарела для October 4
- Каждый тестовый файл подключает `include_once __DIR__.'/../../../../toolbox/vendor/autoload.php'` и `.../../../../../../tests/PluginTestCase.php`. В October 4 файла `tests/PluginTestCase.php` в корне нет (он лежит в `modules/system/tests/PluginTestCase.php`). `phpunit --list-suites` выдаёт на это серию `PHP Warning: include_once(...): Failed to open stream` и завершается с кодом 2, хотя набор тестов перечисляет.
- `phpunit.xml` содержит атрибуты старых версий PHPUnit: `backupStaticAttributes`, `syntaxCheck`, `<filter><whitelist>`.
- При отдельном запуске в `phpunit.xml` плагина не задан `DB_CONNECTION`, поэтому тесты пошли бы в БД из `.env` (MySQL). В корневом `phpunit.xml` October задан `sqlite`, а там тесты упрутся в п. 5.1.
- Сами тесты не запускались, чтобы не трогать рабочую БД.

### 5.5 Прочее
- Совместимость с October v4 заявлена в 1.32.3. Плагин устанавливается на October 4.4.15 (Laravel 12, MySQL), бэкенд работает, **но 5 list-компонентов падают с fatal error — см. P1 в основной части**.
- В `version.yaml` у 1.30.6 записано «Remove lazy params from product/fields config», но в `models/product/fields.yaml` секция `tabs.lazy` сейчас есть (её добавили позже или вернули). На работу это не влияет.

