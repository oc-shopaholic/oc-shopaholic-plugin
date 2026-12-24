# Lovata.Shopaholic 1.33.0 на October CMS 4.4.15: опись функциональных возможностей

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

## 2. Сводная опись возможностей

### 2.1 Каталог
| Возможность | Детали | Проверка |
|---|---|---|
| Товары | Активность, название, URL (slug), категория, **доп. категории**, бренд, артикул, External ID, привязка к сайтам (multisite), анонс, описание (rich editor), превью, галерея | [UI] создан товар «Phone X» |
| Торговые предложения (SKU) | Вкладка «Trade offers» товара, создание в модалке. Полная форма — отдельная страница `offers/update/:id` с вкладками Settings / Prices / Description / Images / **Dimensions and weight**. Поля: активность, название, остаток, артикул, External ID, сайты, вес, габариты, ед. изм., кол-во в упаковке. Ручная сортировка офферов | [UI] создан оффер, остаток 5 |
| Цены | Основная цена и старая цена; **по строке на каждый активный тип цены** (оптовая и т.п.). Скидка = старая − текущая | [UI] основная 999.90 / 1199, оптовая 850. [FE] `discount=199`, `setActivePriceType(1).price = 850` |
| Категории | **Дерево** (родитель), код, иконка, превью, галерея, мультисайт; список-дерево и drag&drop-сортировка (Reorder) | [UI] |
| Бренды | Код, иконка, превью, галерея, мультисайт, ручная сортировка | [UI] |
| Промоблоки | Тип, код, даты начала и окончания, иконка, превью, галерея, привязка товаров (relation add/remove), фильтр по датам в списке | [UI] форма; [код] relation |
| Фильтры списков | Товары: активность, категория, бренд. Остальные: активность. Промоблоки: ещё период дат | [UI] |
| Мультисайт | Поле «Site list» у товаров, офферов, категорий, брендов. Элемент без привязки виден на всех сайтах | [UI] поле; [код] логика |

### 2.2 Справочники и настройки (Settings → Catalog)
| Раздел | Содержимое | Проверка |
|---|---|---|
| Валюты | Название, код, символ, курс (rate), «по умолчанию», External ID, сортировка. По умолчанию создана USD | [UI] создана EUR |
| Типы цен | Название, код, External ID, сортировка | [UI] создан Wholesale. Неактивный тип в форме оффера не показывается |
| Налоги | Название, %, описание, «применять ко всем товарам» (global), привязка к категориям и товарам. Страны и регионы — только при установленном RainLab.Location | [UI] VAT 20 %; [FE] `price_with_tax` = 850 × 1,2 = 1020 |
| Единицы измерения | Название, код | [UI] |
| Basic settings | Проверять активные офферы у активных товаров; разрешить отрицательный остаток; цены включают налог; формула скидки с налогом (3 варианта); ед. изм. размеров, веса и упаковки; скрытие каждой кнопки импорта; CMS-страницы по умолчанию для товара, категории, бренда, промоблока | [UI] |
| Import from XML | Список файлов, путь к картинкам; на вкладках Products / Offers / Prices / Brands / Categories — путь к узлу, маппинг полей, деактивация отсутствующих | [UI] |
| Application settings (Toolbox) | Переводимые URL, очередь писем, **формат цены** (знаки после запятой, разделители), очередь импорта | [UI] |

### 2.3 Импорт
| Канал | Сущности | Проверка |
|---|---|---|
| CSV (October ImportExport) | Товары, офферы (с ценой и остатком), категории, бренды. Параметры CSV, автосопоставление колонок, «Deactivate elements» | [UI] страницы открываются; сам импорт не прогонялся |
| XML (по настройкам) | Товары, офферы, цены, бренды, категории — кнопками в тулбарах и виджетом дашборда | [UI] кнопки есть |
| Консоль | `shopaholic:import_from_xml`, `shopaholic:preconfigure_import_from_xml` (пресет CommerceML / 1С), `shopaholic:check.table.integrity` | Все три зарегистрированы, integrity отработал без ошибок |
| Экспорт | **Отсутствует** | [код] |
| Виджеты дашборда | Import from XML, Import from CSV | [код] |

### 2.4 Фронтенд-компоненты
| Компонент | Назначение | Результат рендера на 4.4.15 |
|---|---|---|
| `ProductPage` | Карточка товара по slug, 404 если не найден | ✅ [FE] |
| `CategoryPage` | Страница категории (поддержка wildcard-пути) | ✅ [FE] `product_count = 1` |
| `BrandPage`, `PromoBlockPage` | Страницы бренда и промоблока | ✅ отдают 404 без slug (ожидаемо) |
| `ProductData`, `CategoryData`, `BrandData`, `PromoBlockData` | Данные по ID, AJAX `onGetData` / `onGetJSONData` | ✅ [FE] |
| `CatalogBreadcrumbs` | Крошки по категории или товару | ✅ [FE] «Phones > Phone X» |
| `ProductList` | Списки товаров с сортировкой (`price|asc`, `price|desc`, `new`, по типу цены) | ❌ **Fatal error** (P1) |
| `CategoryList`, `BrandList`, `PromoBlockList` | Списки и дерево | ❌ **Fatal error** (P1) |
| `CurrencyList` | Список валют, переключение `onSwitch` | ❌ **Fatal error** (P1) |

Доступно на уровне Item/Collection [код]:
- `ProductCollection`: `active()`, `category($id, $withChildren)`, `brand()`, `promoBlock()`, `site()`, `sort()`, `getOfferMinPrice()` / `getOfferMaxPrice()`;
- `OfferItem`: цены с налогом и без, `tax_percent`, конвертация валют, `setActivePriceType()`, `setActiveCurrency()`;
- кеширование всех списков через CCache.

Интеграция с RainLab.Pages: типы пунктов меню каталога [код].

### 2.5 Расширяемость
- Около 20 публичных событий: `shopaholic.*.open`, `*.update.sorting`, `shopaholic.sorting.get.list` и др.
- Точка расширения тулбаров `lovata.backend.extend_list_toolbar`.
- Ленивые вкладки товара под расширения (discounts, coupons, related, reviews).
- Корзины, заказов, оплаты, фильтров, свойств, поиска в плагине **нет**: это отдельные плагины экосистемы (OrdersShopaholic, PropertiesShopaholic, FilterShopaholic и т.д.).

### 2.6 Права и локализация
- 10 прав: по одному на каждый раздел, настройки и XML-импорт.
- 35 языковых каталогов. Реально переведены ru, de, be, uk, ro, ja, fr; остальные — копии английского.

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

Ниже — приложение: детальная опись по исходному коду (модели и колонки, контроллеры, компоненты, коллекции, события).

---

# Приложение. Детальная опись по исходному коду


Источник: `/home/user/oc-shopaholic-plugin` (последний коммит `33b62ce Improve performance`). Зависимость: `Lovata.Toolbox` (`/home/user/october/plugins/lovata/toolbox`, версия 2.3.0). Установленная копия `/home/user/october/plugins/lovata/shopaholic` побайтно совпадает с репозиторием (`diff -rq` расхождений не показал).
Окружение: October CMS на `october/rain` v4.4.15, Laravel v12.78.0, PHP 8.3.6, БД MySQL (`.env`).

Файлы при инспекции не менялись. Все утверждения ниже взяты из кода. Если что-то проверено запуском, это сказано прямо.

---

### 0. Общие сведения

| Параметр | Значение |
|---|---|
| Класс плагина | `Lovata\Shopaholic\Plugin`, `$require = ['Lovata.Toolbox']` |
| composer | `lovata/shopaholic-plugin`, require `lovata/toolbox-plugin: ^2.1.0`, `composer/installers: ~1.0` |
| Лицензия | GNU GPL v3 (`LICENSE.md`, README) |
| Иконка | `oc-icon-book`. Ассеты: `assets/images/icon.svg`, `logo.png`, `shopaholic-banner.png` |
| Необязательные интеграции, на которые есть проверки в коде | RainLab.Translate (`@RainLab.Translate.Behaviors.TranslatableModel`), RainLab.Location (налоги по странам и регионам), RainLab.Pages (типы пунктов меню), Lovata.PropertiesShopaholic, TagsShopaholic, PopularityShopaholic, ReviewsShopaholic и другие |

Плагин реализует **каталог**: товары, торговые предложения (offers), категории, бренды, промоблоки, цены и типы цен, валюты, налоги, единицы измерения, импорт. Корзины, заказов и оплаты в плагине нет: README относит их к расширениям (OrdersShopaholic, PayPal и др.).

---

### 1. Модели (`models/`)

Общая база: большинство моделей используют `Lovata\Toolbox\Traits\Helpers\TraitCached` (свойство `$cached` задаёт поля, которые кешируются в Item-классах) и скоупы пакета `kharanenka/scope`: `ActiveField`, `NameField`, `CodeField`, `SlugField`, `ExternalIDField`, `HiddenField`, `CategoryBelongsTo`.

#### 1.1 `Product`: товар
- Таблица `lovata_shopaholic_products`. Наследуется от `Backend\Models\ImportModel`, поэтому служит и моделью CSV-импорта.
- Колонки: `id`, `active` (bool, default 0), `name`, `slug` (unique), `brand_id`, `category_id`, `external_id`, `code`, `preview_text`, `description`, `deleted_at` (soft delete), timestamps. Индексы: name, code, external_id, brand_id, category_id.
- Трейты: `Validation`, `SoftDelete`, `Sluggable` (`$slugs = ['slug' => 'name']`), `Purgeable`, `Nullable`, `ActiveField`, `NameField`, `CategoryBelongsTo`, `SlugField`, `CodeField`, `ExternalIDField`, `TraitCached`, `MultisiteHelperTrait`.
- Переводимые поля: `name`, `preview_text`, `description`. Если в настройках Toolbox включено `slug_is_translatable`, добавляется `slug` (`['slug', 'index' => true]`, см. `ProductModelHandler::subscribe`).
- Валидация: `name` required; `slug` required и unique. При импорте (`action == import`) добавляется правило `external_id` required.
- Вложения: `attachOne`: `preview_image`, `import_file` (непубличный). `attachMany`: `images`.
- Связи:
  - `hasMany offer` → `Offer`
  - `belongsTo category`, `brand`
  - `belongsToMany additional_category` → `Category` (таблица `lovata_shopaholic_additional_categories`)
  - `belongsToMany promo_block` → `PromoBlock` (таблица `lovata_shopaholic_promo_block_relation`, otherKey `promo_id`)
  - `belongsToMany site` → `System\Models\SiteDefinition` (таблица `lovata_shopaholic_product_site_relation`)
- Скоупы: `getByBrand($id)`, `getByCategories(array)` (основная категория или дополнительные), плюс скоупы из трейтов (`active()`, `getBySlug()` и т.д.).
- `beforeValidate()` генерирует slug, если он пуст. `importData()` выполняет CSV-импорт через `ImportProductModelFromCSV` с флагом деактивации.
- В PHPDoc перечислены свойства, которые добавляют плагины-расширения (Properties, Popularity, Reviews, Related, Accessories, Search/Sphinx, Discounts, Coupons, Campaigns, Labels, Subscriptions, YandexMarket, Facebook, VKontakte, Downloadable file). Это только аннотации, сам Shopaholic этих полей не создаёт.

#### 1.2 `Offer`: торговое предложение (SKU)
- Таблица `lovata_shopaholic_offers`, наследуется от `ImportModel`.
- Колонки:
  - `id`, `active`, `product_id`, `name`, `code`, `external_id`
  - `quantity` (integer, default 0; с v1.28.0 может быть отрицательным)
  - `weight`, `height`, `length`, `width` (double), `measure_of_unit_id`, `quantity_in_unit` (double), `measure_id`
  - `sort_order`, `preview_text`, `description`, `deleted_at`, timestamps
  - Колонки `price` и `old_price` удалены миграцией `update_table_offers_remove_price_field.php`: цены перенесены в `lovata_shopaholic_prices`.
- Трейты: `Validation`, `SoftDelete`, `Purgeable`, `ActiveField`, `NameField`, `CodeField`, `ExternalIDField`, `PriceHelperTrait`, `TraitCached`, `MultisiteHelperTrait`, `Sortable`.
- Переводимые поля: `name`, `preview_text`, `description`. Валидация: `name` required.
- Вложения: `preview_image`, `import_file`, `images`.
- Связи:
  - `belongsTo product`, `measure_of_unit` (Measure, key `measure_of_unit_id`), `measure` (Measure)
  - `morphOne main_price` → `Price` (условие `price_type_id is NULL`, базовая цена)
  - `morphMany price_link` → `Price` (условие `price_type_id is NOT NULL`, цены по типам)
  - `belongsToMany site` (таблица `lovata_shopaholic_offer_site_relation`)
- Виртуальные атрибуты (`$appends`): `price`, `price_value`, `old_price`, `old_price_value`, `discount_price`, `discount_price_value`, `price_list`. `$arPriceField = ['price','old_price','discount_price']`: через `PriceHelperTrait` к каждому полю есть отформатированная строка и `*_value` (float).
- Работа с ценами:
  - `setPriceAttribute`, `setOldPriceAttribute` и `setPriceListAttribute` (массив `[price_type_id => ['price', 'old_price']]`, ключ `0` означает базовую цену) запоминают значения.
  - `afterSave()` записывает их в `Price` через `savePriceValue()` и `savePriceListValue()`.
- `setActivePriceType($id)` и `setActiveCurrency($code)` переключают тип цены и валюту при чтении. Цена пересчитывается через `CurrencyHelper::convert()`.
- `setQuantityAttribute`: отрицательное значение заменяется на 0, если в настройках не включено `allow_negative_offer_quantity`. `setQuantityInUnitAttribute`: значение не может быть меньше 0.
- `getTaxPercentAttribute()` отдаёт процент налога через `OfferItem`.
- Скоупы: `getByProduct($id)`, `getByQuantity($value, $condition = '=')`.

#### 1.3 `Category`: категория (дерево)
- Таблица `lovata_shopaholic_categories`: `active`, `name`, `slug` (unique), `code`, `external_id`, `preview_text`, `description`, `parent_id`, `nest_left`, `nest_right`, `nest_depth`, timestamps.
- Трейты: `Validation`, **`NestedTree`**, `Sluggable`, `ActiveField`, `NameField`, `SlugField`, `CodeField`, `ExternalIDField`, `TraitCached`, `MultisiteHelperTrait`. **SoftDelete не используется.**
- Переводимые поля: `name`, `preview_text`, `description`. Валидация: `name` required, `slug` required и unique.
- Вложения: `preview_image`, **`icon`**, `import_file`, `images`.
- Связи: `hasMany product`, `belongsToMany product_link` (дополнительные категории товаров), `morphToMany site` (таблица `lovata_shopaholic_entity_site_relation`, morph-имя `entity`).
- Скоуп `getByParentID($id)`. CSV-импорт идёт через `ImportCategoryModelFromCSV`.

#### 1.4 `Brand`: бренд
- Таблица `lovata_shopaholic_brands`: `active`, `name`, `slug` (unique), `code`, `external_id`, `preview_text`, `description`, `sort_order`, timestamps.
- Трейты: `Validation`, **`Sortable`**, `Sluggable`, скоупы, `TraitCached`, `MultisiteHelperTrait`. SoftDelete нет.
- Переводимые поля: `name`, `preview_text`, `description`. Вложения: `preview_image`, `icon`, `import_file`, `images`.
- Связи: `hasMany product`, `morphToMany site` (`lovata_shopaholic_entity_site_relation`).

#### 1.5 `PromoBlock`: промоблок (подборка товаров)
- Таблица `lovata_shopaholic_promo_block`: `active`, `hidden`, `name`, `slug` (unique), `type`, `code`, `date_begin` (обязательна), `date_end`, `preview_text`, `description`, `sort_order`, timestamps.
- Трейты: `Validation`, `Sortable`, `Sluggable`, `ActiveField`, `NameField`, `CodeField`, `SlugField`, **`HiddenField`**, `TraitCached`.
- Валидация: `name`, `type`, `date_begin` и `slug` (unique) обязательны.
- Вложения: `preview_image`, `icon`, `images`. Связь `belongsToMany product` (таблица `lovata_shopaholic_promo_block_relation`, key `promo_id`).
- Типы: константа `PROMO_BLOCK_TYPE = 'promo_block'`. Список типов расширяется событием `shopaholic.promo_block.get.type.list` (`getTypeList()`, `getTypeOptions()`).
- Константа `EVENT_GET_PRODUCT_LIST = 'shopaholic.promo_block.get.product.list'`: через это событие расширения добавляют товары в промоблок.

#### 1.6 `Price`: цена (полиморфная)
- Таблица `lovata_shopaholic_prices`: `item_id`, `item_type`, `price` decimal(15,2), `old_price` decimal(15,2), `price_type_id` (nullable), timestamps. Индексы на всех полях.
- `morphTo item`, `belongsTo price_type`. `PriceHelperTrait` с полями `price`, `old_price`, `discount_price`.
- `discount_price_value` вычисляется как `old_price - price`, если `old_price > 0`.
- Скоупы: `getByItemID`, `getByItemType`, `getByPriceType` (null означает базовую цену).

#### 1.7 `PriceType`: тип цены (оптовая, розничная и т.п.)
- Таблица `lovata_shopaholic_price_types`: `active`, `name`, `code` (в модели required и unique), `external_id`, `currency_id`, `sort_order`, soft delete.
- Трейты: `Validation`, `SoftDelete`, `Sortable`, скоупы, `TraitCached`. Связь `belongsTo currency`. Поле `currency_id` есть в БД, но не входит в `fillable` и не выводится в форме бэкенда.

#### 1.8 `Currency`: валюта
- Таблица `lovata_shopaholic_currency`: `active`, `is_default`, `name`, `code` (unique), `symbol`, `rate` decimal, `external_id`, `sort_order`, soft delete.
- Трейты: `Validation`, `SoftDelete`, `Sortable`, скоупы, `TraitCached`. Валидация: `name`, `symbol`, `code` (unique).
- `afterSave()`: если валюту отметили валютой по умолчанию, флаг `is_default` снимается со всех остальных. Скоуп `isDefault()`. Метод `isActive()` сравнивает валюту с активной валютой из `CurrencyHelper`.
- Сидер `seeder_create_default_currency.php` создаёт валюту USD ($, rate 1), если валют ещё нет. Если в старых настройках задано `currency`, берётся оно.

#### 1.9 `Tax`: налог
- Таблица `lovata_shopaholic_taxes`: `active`, `is_global`, `percent` decimal, `name`, `description`, `sort_order`, soft delete.
- Трейты: `Validation`, `SoftDelete`, `Sortable`, скоупы, `TraitCached`. Валидация: `name`, `percent`.
- Связи `belongsToMany`:
  - `category` (`lovata_shopaholic_tax_category_link`)
  - `product` (`lovata_shopaholic_tax_product_link`)
  - `country` → `RainLab\Location\Models\Country` (`lovata_shopaholic_tax_country_link`)
  - `state` → `RainLab\Location\Models\State` (`lovata_shopaholic_tax_state_link`)
- Без RainLab.Location связи `country` и `state` удаляются из модели (`TaxModelHandler`), а одноимённые поля убираются из формы (`ExtendTaxFieldsHandler`).

#### 1.10 `Measure`: единица измерения
- Таблица `lovata_shopaholic_measure`: `name`, `code`, timestamps. Переводится поле `name`. Валидация: `name` required.
- Миграция `create_table_measure.php` переносит записи из старой таблицы плагина PropertiesShopaholic, если она есть (по версии 1.25.0 модель перенесена из Properties for Shopaholic).

#### 1.11 `Settings` (`lovata_shopaholic_settings`, наследник `Lovata\Toolbox\Models\CommonSettings`)
Поля `models/settings/fields.yaml`:

| Вкладка | Поле | Тип / назначение |
|---|---|---|
| Настройки | `check_offer_active` | checkbox: в список активных попадают только товары, у которых есть активный оффер (`product/ActiveListStore`) |
| | `allow_negative_offer_quantity` | checkbox: разрешает отрицательный остаток |
| Налоги | `price_include_tax` | checkbox: цена в бэкенде уже включает налог |
| | `formula_calculate_discount_from_price` | radio: `discount_from_backend_price`, `discount_from_price_without_tax`, `discount_from_price_with_tax`. **В коде Shopaholic не читается**, предназначено для плагинов-расширений |
| Размеры | `dimensions_measure`, `weight_measure`, `measure_of_unit` | dropdown из `Measure`. Используются в подписях полей оффера и в `OfferItem` |
| Импорт | `hide_{brand,category,product,offer}_import_from_csv`, `hide_{brand,category,product,offer,price}_import_from_xml` | Скрывают кнопки импорта в тулбарах и виджетах. Виджеты дополнительно читают `hide_property_import_from_*`, хотя в форме таких полей нет |
| Страницы | `default_product_page_id`, `default_category_page_id`, `default_brand_page_id`, `default_promo_block_page_id` | dropdown CMS-страниц (`PageHelper::getPageNameList`) |

#### 1.12 `XmlImportSettings` (`lovata_shopaholic_xml_import_settings`)
- Настройки XML-импорта: `file_list` (repeater с путями), `image_folder`.
- Для каждой сущности (product, offer, price, brand, category):
  - `*_file_path`: индекс файла из `file_list`;
  - `*_path_to_list`: XPath-подобный путь к списку элементов;
  - `*_deactivate`: деактивировать элементы, которых нет в файле;
  - repeater сопоставления `field` ↔ `path_to_field`.
- Список полей для сопоставления отдают методы `getProductFields()`, `getOfferFields()`, `getPriceFields()`, `getBrandFields()`, `getCategoryFields()`. Они вызывают `getFields()` импортёров.

#### 1.13 Прочие таблицы и миграции
- Связующие таблицы: `lovata_shopaholic_additional_categories`, `..._promo_block_relation`, `..._product_site_relation`, `..._offer_site_relation`, `..._entity_site_relation` (полиморфная: Category, Brand), `..._tax_{category,product,country,state}_link`.
- `update_table_users_add_currency_field.php` добавляет `active_currency_code` в `lovata_buddies_users` (если есть Lovata.Buddies) и/или в `users` (RainLab.User).
- Сидеры:
  - `seeder_price_format.php` копирует `decimals`, `dec_point`, `thousands_sep` в настройки Toolbox;
  - `seeder_transfer_offer_prices.php` переносит цены из колонок offers в `prices`.
- Цепочка миграций для `version.yaml`: от 1.0.0 до 1.33.0. Ключевые этапы:
  - 1.10.0: дополнительные категории;
  - 1.13.0–1.21.0: промоблоки, валюты, налоги, типы цен, вынос цен в отдельную таблицу;
  - 1.25.0: единицы измерения и размеры;
  - 1.28.0: отрицательный остаток, иконки, страницы по умолчанию;
  - 1.31.0: мультисайт;
  - 1.32.0: сортировка офферов;
  - 1.32.3: совместимость с October v4.

---

### 2. Бэкенд

#### 2.1 Навигация (`plugin.yaml`)
- Главное меню **`shopaholic-menu-main`** (Каталог, `icon-th-large`, право `shopaholic-menu-*`), боковое меню:
  - `shopaholic-menu-products`: Товары (`lovata/shopaholic/products`, право `shopaholic-menu-product`)
  - `shopaholic-menu-categories`: Категории (право `shopaholic-menu-category`)
  - `shopaholic-menu-brands`: Бренды (право `shopaholic-menu-brand`)
- Главное меню **`shopaholic-menu-promo`** (Промо, `oc-icon-money`), подменю `shopaholic-menu-promo-block`: Промоблоки.

#### 2.2 Права (`permissions`, вкладка `lang.tab.permissions`)
`shopaholic-menu-category`, `shopaholic-menu-brand`, `shopaholic-menu-product`, `shopaholic-settings`, `shopaholic-menu-promo-block`, `shopaholic-menu-currency`, `shopaholic-menu-tax`, `shopaholic-menu-price-type`, `shopaholic-menu-measure`, `shopaholic-menu-import-xml-file`. Всего 10.

#### 2.3 Страницы настроек (`registerSettings`, категория `lang.tab.settings`)
| Ключ | Что открывает | order | Право |
|---|---|---|---|
| `shopaholic-menu-main-settings` | модель `Settings` | 100 | `shopaholic-settings` |
| `shopaholic-menu-measure` | `lovata/shopaholic/measures` | 1650 | `shopaholic-menu-measure` |
| `shopaholic-menu-currency` | `lovata/shopaholic/currencies` | 1800 | `shopaholic-menu-currency` |
| `shopaholic-menu-tax` | `lovata/shopaholic/taxes` | 1900 | `shopaholic-menu-tax` |
| `shopaholic-menu-price-types` | `lovata/shopaholic/pricetypes` | 2000 | `shopaholic-menu-price-type` |
| `shopaholic-menu-import-xml-file` | модель `XmlImportSettings` | 8000 | `shopaholic-menu-import-xml-file` |

#### 2.4 Контроллеры (`controllers/`)
| Контроллер | Поведения | Особенности |
|---|---|---|
| `Products` | List, Form, Relation, ImportExport | Фильтр: `active` (switch), `category` (скоуп `getByCategories`), `brand`. Колонки: name, active, category_name, brand_name, code, slug, id, external_id, created_at, updated_at. Relation `offer` (manage и view, toolbar `create\|delete`, `showReorder: true`, поиск, 10 записей на страницу). AJAX: `onImportFromXML`, `onImportOffersFromXML`, `onImportPricesFromXML`. После `relationOfferViewList::onReorder` сбрасывается кеш `ProductItem` (переопределён `runAjaxHandler`). В конструкторе вызывается `CurrencyHelper::disableActiveCurrency()`, чтобы бэкенд показывал цены в валюте по умолчанию |
| `Offers` | Form, Relation, ImportExport | Собственного списка нет: офферы редактируются через relation товара и страницы `offers/update/:id`, `offers/import`. Поле `price_list` выводится партиалом `views/offer_price_list.htm`: таблица «базовая цена + цена по каждому активному типу цены» (price и old_price). Вкладку «Размеры» добавляет `ExtendOfferFieldsHandler`: measure, weight, height, length, width, quantity_in_unit, measure_of_unit, к подписям дописывается единица измерения из настроек |
| `Categories` | List (`showTree: 1`), Form, Reorder, Relation, ImportExport | Фильтр `active`. AJAX `onImportFromXML`. `onReorder` порождает событие `shopaholic.category.update.sorting`. `config_relation.yaml` пустой |
| `Brands` | List, Form, Reorder, ImportExport | Сортировка по умолчанию `sort_order asc`. Фильтр `active`. AJAX `onImportFromXML`. `onReorder` → `shopaholic.brand.update.sorting` |
| `PromoBlocks` | List, Form, Reorder, Relation | Фильтры: `active`, `date_begin` и `date_end` (daterange). Relation `product` (toolbar `add\|remove`). `onReorder` → `shopaholic.promo_block.update.sorting` |
| `Currencies` | List, Form, Reorder | Контекст настроек. Фильтр `active`. `onReorder` → `shopaholic.currency.update.sorting` |
| `PriceTypes` | List, Form, Reorder | Поля формы: active, name, code, external_id. `onReorder` → `shopaholic.price_type.update.sorting` |
| `Taxes` | List, Form, Reorder, Relation | Relations `category`, `product`, `country`, `state` (последние два берут списки RainLab.Location, toolbar `add\|remove`). `onReorder` → `shopaholic.tax.update.sorting` |
| `Measures` | List, Form | Поля: name, code |

- Кнопки тулбаров (`_list_toolbar.htm`):
  - «Создать» и «Удалить выбранные» (`onDelete`);
  - «Изменить порядок», где есть ReorderController;
  - «Импорт из CSV» (у товаров ещё «Импорт офферов из CSV»);
  - «Импорт из XML» (у товаров ещё «Импорт офферов из XML» и «Импорт цен из XML»), видимость каждой кнопки зависит от настроек `hide_*`.
  - Во всех тулбарах есть точка расширения `fireViewEvent('lovata.backend.extend_list_toolbar', [$this])`.
- Импорт/экспорт (`config_import_export.yaml`): секции **только `import`** для Brand, Category, Product и Offer. **Экспорта нет.** В форме импорта есть чекбокс `deactivate`. Колонки:
  - Brand: external_id, active, name, code, preview_text, description, preview_image, images.
  - Category: те же и `parent_id`.
  - Product: те же и `brand_id`, `category_id`, `additional_category`.
  - Offer: external_id, product_id, active, name, code, price, old_price, quantity, weight, height, length, width, measure_id, quantity_in_unit, measure_of_unit, preview_text, description, preview_image, images.
- Мультисайт в формах: поле `site_list` (checkboxlist с `quickselect`) у Product, Offer, Category и Brand. Варианты отдаёт `MultisiteHelperTrait::getSiteListOptions`.
- Формы товара: вкладки помечены `lazy` (offer и вкладки расширений: discounts, coupons, related, reviews).

#### 2.5 Виджеты дашборда (`registerReportWidgets`)
- `Widgets\ImportFromXML`: чекбоксы сущностей import-brands, categories, properties (если есть PropertiesShopaholic), products, offers, prices. AJAX `onImportFromXML` запускает импортёры и показывает Flash-отчёт (создано, обновлено, пропущено, обработано).
- `Widgets\ImportFromCSV`: ссылки на страницы CSV-импорта (offer, product, brand, category и property, если есть PropertiesShopaholic). Видимость зависит от `hide_*_import_from_csv`.
- Form widgets, list column types, mail templates, markup tags (Twig) и планировщик **не регистрируются** (`registerMarkupTags`, `registerFormWidgets` и т.п. в коде отсутствуют).

---

### 3. Фронтенд-компоненты (`components/`)

Базовые классы Toolbox:
- `ElementPage` даёт свойства `slug` (default `{{ :slug }}`), `slug_required` (1), `smart_url_check` (0, если компонент проверяет URL), `skip_error` (0) и `has_wildcard` (0, если компонент поддерживает wildcard). `onRun()` отдаёт 404, если элемент не найден.
- `ElementData` даёт AJAX `onGetData`, `onGetJSONData` (параметр `element_id`), `onAjaxRequest` и метод `get($id)`.
- `SortingElementList` берёт активную сортировку из `Input::get('sort')`, иначе из свойства `sorting`, и отдаёт её через `getSorting()`.

| Alias | Класс | Свойства | AJAX / методы | Назначение |
|---|---|---|---|---|
| `ProductList` | `ProductList` (SortingElementList) | `sorting`: no, price\|asc, price\|desc, new; popularity\|desc при PopularityShopaholic; rating\|desc и rating\|asc при ReviewsShopaholic | `make($ids)` → `ProductCollection`, `onAjaxRequest` | Списки товаров |
| `ProductPage` | `ProductPage` (ElementPage, smart URL) | slug, slug_required, smart_url_check, skip_error | `get()` | Карточка товара (активный товар по slug с учётом переводимого slug и сайта), событие `shopaholic.product.open` |
| `ProductData` | `ProductData` (ElementData) | – | `get($id)`, `onGetData`, `onGetJSONData` | Данные товара по ID |
| `CategoryList` | `CategoryList` | – | `make()` → `CategoryCollection`, `onAjaxRequest` | Списки и дерево категорий |
| `CategoryPage` | `CategoryPage` (ElementPage, smart URL, **wildcard**) | + `has_wildcard` | `get()` | Страница категории. С wildcard проверяется вложенный путь `parent/child/slug`. Событие `shopaholic.category.open` |
| `CategoryData` | `CategoryData` | – | как ElementData | |
| `BrandList` / `BrandPage` / `BrandData` | аналогично | `BrandPage` – smart URL | | Событие `shopaholic.brand.open` |
| `PromoBlockList` | `PromoBlockList` (SortingElementList) | `sorting`: default, date_begin\|asc/desc, date_end\|asc/desc | `make()`, `onAjaxRequest` | |
| `PromoBlockPage` / `PromoBlockData` | аналогично | | | Событие `shopaholic.promo_block.open`. Проверки сайта у промоблока нет |
| `CurrencyList` | `CurrencyList` | – | `make()`, **`onSwitch`** (параметр `currency`), `switch($code)`, `onAjaxRequest` | Переключение активной валюты (сохраняется в user storage, cookie по умолчанию) |
| `CatalogBreadcrumbs` | `Breadcrumbs` | – | `getByCategoryID($id)`, `getByProductID($id)`, `getByTagID($id)` (только с TagsShopaholic) | Хлебные крошки по дереву категорий |

Интеграция с RainLab.Pages (`ExtendMenuHandler`) добавляет типы пунктов меню `shop-catalog`, `shop-category` и `all-shop-categories` (классы `CatalogMenuType`, `CategoryMenuType`, `AllCategoriesMenuType`) и слушает события `pages.menuitem.listTypes`, `getTypeInfo`, `resolveItem`.

---

### 4. Item / Collection / Store

#### 4.1 Подход к кешированию
- **Item** (`ElementItem` из Toolbox) кеширует данные модели (поля из `$cached` плюс `getElementData()`) через `Kharanenka\Helper\CCache` с тегами. `ClassName::clearCache($id)` сбрасывает кеш. Связи описаны в `$relationList` и разрешаются в Item или Collection.
- **Store** (`AbstractStore*`) кеширует списки ID навсегда (`CCache::forever`) под ключом фильтра. Сбрасывают их ModelHandler'ы и RelationHandler'ы (`classes/event/*`) при create, save, delete, restore, attach/detach и reorder.
- **Collection** (`ElementCollection`) хранит список ID и пересекает его со Store. Базовые методы Toolbox: `intersect`, `applySorting`, `merge`, `diff`, `all`, `skip`, `take`, `exclude`, `random`, `page`, `first`, `last`, `shift`, `unshift`, `pop`, `push`, `pluck`, `implode`, `getNearestNext`, `getNearestPrev`, `save`/`saved`/`copy`, `count`, `has`, `find`, `getIDList`, `getKeyList`, `isEmpty`/`isNotEmpty`.

#### 4.2 Коллекции
| Коллекция | Методы |
|---|---|
| `ProductCollection` | `sort($sorting)`, `active()`, `category($ids, $bWithChildren = false)`, `brand($id)`, `promo($id)` (с товарами из события расширений), `promoBlock($id)`, `getOfferMinPrice($priceTypeCode = null)`, `getOfferMaxPrice($priceTypeCode = null)`, `site($siteId = null)`. Аннотации методов расширений: `filterByPrice`, `filterByBrandList`, `filterByDiscount`, `filterByQuantity`, `filterByProperty` (FilterShopaholic), `tag`, `discount`, `couponGroup`, `campaign`, `search`, `compare`, `wishList`, `viewed`, `label` |
| `OfferCollection` | `sort($sorting)`, `active()`, `getTotalQuantity()`, `site()` |
| `CategoryCollection` | `tree()` (категории верхнего уровня, `nest_left asc`), `active()`, `site()` |
| `BrandCollection` | `sort()` (sort_order), `active()`, `category($ids, $bWithChildren = false)`, `site()` |
| `PromoBlockCollection` | `sort($sorting)`, `active()`, `hidden()`, `notHidden()` |
| `CurrencyCollection`, `TaxCollection` | `sort()`, `active()` |

#### 4.3 Store и сортировки
- `ProductListStore`: `active`, `category`, `brand`, `sorting`, `promo_block`, `site`. Константы:
  - `SORT_NO='no'`, `SORT_PRICE_ASC='price|asc'`, `SORT_PRICE_DESC='price|desc'`, `SORT_NEW='new'` (по id desc);
  - `SORT_POPULARITY_DESC`, `SORT_RATING_DESC`, `SORT_RATING_ASC`.
  - Сортировка по цене конкретного типа задаётся строкой `price|asc|<code>`.
  - Нестандартные сортировки (popularity, rating и любые другие) получаются через событие `shopaholic.sorting.get.list`. Сам Shopaholic их не вычисляет.
- `OfferListStore`: `active`, `sorting` (no, price\|asc, price\|desc, new, `price|asc|<code>`; нестандартные сортировки через `shopaholic.sorting.offer.get.list`), `site`.
- `CategoryListStore`: `top_level`, `active`, `site`. `BrandListStore`: `active`, `sorting`, `category`, `site`.
- `PromoBlockListStore`: `active`, `sorting` (`SORT_DEFAULT`, date_begin/date_end asc/desc; нестандартные через `shopaholic.promo_block.sorting.get.list`), `hidden`, `not_hidden`.
- `CurrencyListStore`, `TaxListStore`: `active`, `sorting`.
- Мультисайт: `ListBySiteStore` отдаёт элементы, привязанные к сайту, **или не привязанные ни к одному сайту** (`orDoesntHave('site')`).
- Активные товары: при `check_offer_active` учитываются только товары с активными офферами.
- `ProductItem.offer_id_list` содержит только активные офферы, упорядоченные по `sort_order`.

#### 4.4 Item-классы
- `ProductItem`: поля модели, `category`, `additional_category`, `brand`, `offer`, `offer_id_list`, `trashed`. Методы `isActive()`, `getPageUrl($pageCode, $removeParams, $addParams)`, `getPageParamList()`.
- `OfferItem`:
  - Цены: `price`, `old_price`, `discount_price` и их `*_value`; варианты `tax_*`, `*_with_tax`, `*_without_tax`; `price_list`.
  - Валюта: `currency` (символ), `currency_code`.
  - Налоги: `tax_percent`, `tax_list`.
  - Остаток: `quantity`. Размеры и единицы: `measure`, `measure_of_unit`, `dimensions_measure`, `weight_measure`.
  - Методы `setActivePriceType()`, `setActiveCurrency()`, `isActive()`.
- `CategoryItem`: `parent`, `children`, `children_id_list`, `product_count` (кешируется, сбрасывается `clearProductCount()`), `nest_depth`. Метод `getPageUrl()` учитывает вложенные slug (wildcard).
- `BrandItem`, `PromoBlockItem` (`product` → ProductCollection), `CurrencyItem` (`isActive()`), `TaxItem` (`isAvailableForCategory()` рекурсивно поднимается по родителям, `isAvailableForProduct()`, `isAvailableForCountry()`, `isAvailableForState()`), `MeasureItem`.

---

### 5. Цены, валюты, налоги, остатки

- **Типы цен.** Базовая цена хранится в `Price` с `price_type_id = NULL`, дополнительные — по одной записи на `PriceType`. В бэкенде все цены видны в одной таблице на форме оффера. Активный тип выбирается через `PriceTypeHelper::switchActive($code)` (только в памяти на время запроса). `getActivePriceTypeID()`, `getActivePriceTypeCode()` и `findByCode()` возвращают текущий тип. В v1.23.0 добавлен «вывод каталога с активным типом цены».
- **Валюты.** Используется `CurrencyHelper` (singleton):
  - `getActive()`, `getDefault()`, `getActiveCurrencyCode()` и `getActiveCurrencySymbol()` отдают текущую и базовую валюту;
  - `getCurrencySymbol($code)`, `getCurrencyCode($code)` ищут валюту по коду;
  - `switchActive($code)` и `resetActive()` переключают активную валюту и сохраняют выбор в `UserStorage` (по умолчанию `CookieUserStorage`, поле `active_currency_code`);
  - `disableActiveCurrency()` сбрасывает отображение на валюту по умолчанию;
  - `convert($price, $to = null)` пересчитывает по формуле `round(default.rate * price / to.rate)`.
- **Налоги.** `TaxHelper`:
  - `switchCountry($code)`, `switchState($code)`, `getActiveCountry()`, `getActiveState()` задают и отдают страну и регион покупателя;
  - `getTaxList()` возвращает активные налоги в порядке сортировки;
  - `getTaxPercent()` суммирует проценты;
  - `getPriceWithTax()` и `getPriceWithoutTax()` учитывают настройку `price_include_tax`;
  - `calculatePriceWithTax()` считает `p*(100+t)/100`, `calculatePriceWithoutTax()` считает `p*100/(100+t)`.
  - Налог применяется к офферу (`OfferItem::getAppliedTaxList`), если он **глобальный (`is_global`) или** подходит хотя бы по одному признаку: категория товара (с учётом родителей), сам товар, активная страна или активный регион (логика ИЛИ).
- **Единицы измерения и размеры** описаны в п. 1.10, 1.11 и 2.4.
- **Остатки.** Поле `Offer.quantity` (int) хранит количество. Отрицательные значения разрешает только `allow_negative_offer_quantity`. Есть скоуп `getByQuantity` и `OfferCollection::getTotalQuantity()`. Резервирования и складов в плагине нет.

---

### 6. Импорт, консоль, события

#### 6.1 Консольные команды (`Plugin::register`)
| Команда | Класс | Что делает |
|---|---|---|
| `shopaholic:check.table.integrity` | `CheckTableIntegrity` | Повторно выполняет `up()` у списка миграций, которые добавляют колонки в чужие таблицы: `active_currency_code` в users, а также миграции Compare, Orders, Search, Sphinx, ViewedProducts, WishList. Миграции, файлы которых отсутствуют, пропускаются |
| `shopaholic:import_from_xml` | `ImportFromXML` | Импорт по `XmlImportSettings`, порядок brand → category → property (если есть класс PropertiesShopaholic) → product → offer → price. Опция `--import=brand,category,...` выбирает сущности. Показывает прогресс-бар и итоги (создано, обновлено, пропущено, обработано) |
| `shopaholic:preconfigure_import_from_xml` | `PreconfigureImportSettingsFromXML` | Интерактивно предлагает выбрать пресет. Пресет один: **«1C:Enterprise»** (CommerceML, `import.xml` и `offers.xml`, поля Ид, Наименование, Штрихкод, Группы, Картинка, Остатки, Цены). Команда перезаписывает `system_settings` и вызывает `cache:clear` |

#### 6.2 Классы импорта (`classes/import`)
- CSV (`ImportBrandModelFromCSV`, `ImportCategoryModelFromCSV`, `ImportProductModelFromCSV`, `ImportOfferModelFromCSV`): работают от `external_id`, создают или обновляют записи. После импорта деактивируют элементы, которых не было в файле, если отмечено `deactivate`.
  - Товар: связи brand, category и additional_category ищутся по их `external_id`.
  - Оффер: связи product, measure и measure_of_unit ищутся аналогично; quantity нормализуется.
  - Категория: родитель задаётся через `parent_id` (external_id).
- XML (`Import*ModelFromXML`, `ImportOfferPriceFromXML`, `ParseCategoryXMLNode`): наследуют `Lovata\Toolbox\Classes\Helper\AbstractImportModelFromXML`. Импорт категорий поддерживает вложенные `children`. Импорт цен (`ImportOfferPriceFromXML`, модель `Offer`) сопоставляет только поля `external_id`, `active`, `price`, `old_price` и `quantity`; другие поля можно добавить событием `shopaholic.price.extend_xml_import_fields`. Сопоставления с типами цен (`price_list`) в стандартном наборе нет. Отрицательный `quantity` всегда обнуляется в `setQuantityField()`, настройку `allow_negative_offer_quantity` импорт не учитывает. То же делают XML- и CSV-импорт офферов (`setQuantityField`).
- Формат XLSX **не поддерживается**: в коде есть только CSV через ImportExportController и XML.

#### 6.3 Публичные события, которые порождает плагин
| Событие | Где | Назначение |
|---|---|---|
| `shopaholic.product.open` / `category.open` / `brand.open` / `promo_block.open` | `*Page::getElementObject` | Открытие карточки (например, для подсчёта популярности и просмотров) |
| `shopaholic.{brand,category,currency,price_type,promo_block,tax}.update.sorting` | `onReorder` контроллеров | Сброс кешей сортировки |
| `shopaholic.sorting.get.list` | `store/product/SortingListStore` | Нестандартная сортировка товаров |
| `shopaholic.sorting.offer.get.list` | `store/offer/SortingListStore` | Нестандартная сортировка офферов |
| `shopaholic.promo_block.sorting.get.list` | `store/promoblock/SortingListStore` | Нестандартная сортировка промоблоков |
| `shopaholic.promo_block.get.type.list` | `PromoBlock::getTypeList` | Новые типы промоблоков |
| `shopaholic.promo_block.get.product.list` | `ProductCollection::promo` | Товары промоблока, добавленные расширениями |
| `shopaholic.product.category.clear` | `store/product/ListByCategoryStore` | Сброс кеша товаров категории |
| `shopaholic.{product,offer,price,brand,category}.extend_xml_import_fields` | константы `EXTEND_FIELD_LIST`, событие порождает Toolbox `AbstractImportModelFromXML` | Новые поля для сопоставления в XML-импорте |
| `shopaholic.{...}.extend_xml_import_data` | `EXTEND_IMPORT_DATA` | Изменение данных импортируемой записи |
| `model.beforeImport` / `model.afterImport` | Toolbox `AbstractImportModel` | Хуки импорта (CSV и XML) |
| `lovata.backend.extend_list_toolbar` | view-событие во всех `_list_toolbar.htm` | Новые кнопки в тулбарах |

#### 6.4 Обработчики событий (`classes/event`)
- ModelHandler'ы: `Brand`, `Category`, `Currency`, `Measure`, `Offer`, `Price`, `Product`, `PromoBlock`, `Tax`. Обработчики сбрасывают кеши Item и Store при изменении active, category_id, brand_id, product_id, sort_order, site_list и цены.
- При удалении товара все его офферы деактивируются (`ProductModelHandler::processOfferAfterDelete`).
- RelationHandler'ы: `ProductRelationHandler` (promo_block, additional_category), `PromoBlockRelationHandler`, `TaxRelationHandler`.
- Обработчики полей бэкенда: `ExtendOfferFieldsHandler` (вкладка размеров), `ExtendTaxFieldsHandler` (убирает country и state без RainLab.Location).
- `ExtendMenuHandler`: интеграция с RainLab.Pages.

---

### 7. Точки расширения и API для других плагинов
- Модели расширяются стандартным `Model::extend` (README: «architecture of the plugins allows extending…»). Много PHPDoc-аннотаций для полей и связей экосистемы.
- Перечисленные выше события сортировок, типов промоблоков, XML-импорта и тулбаров.
- Хелперы-синглтоны `CurrencyHelper`, `TaxHelper`, `PriceTypeHelper`, `MeasureHelper` (`getDimensionsMeasureItem`, `getWeightMeasureItem`).
- Коллекции и Item из Toolbox (методы добавляются через `extend`/`addDynamicMethod`, на что указывают аннотации).
- Twig-фильтров и функций плагин не регистрирует. Форматирование цен идёт через `PriceHelperTrait` и Toolbox.
- CONTRIBUTING.md содержит только процесс Pull Request и Code of Conduct, технических точек расширения в нём нет.

---

### 8. Языки (`lang/`)
- 35 каталогов: ar, be, bg, ca, cs, da, de, el, **en**, es, et, fa, fi, fr, hu, id, it, ja, kk, ko, ky, lt, lv, nb, nl, pl, pt, ro, **ru**, sk, sv, tr, uk, vi, zh. Синхронизация через Crowdin (`crowdin.yml`).
- Фактическая полнота (сравнение листовых ключей с `en`, 166 ключей):
  - **ru**: 162 ключа, почти всё переведено. Не хватает 7 ключей: `field.dimensions_measure`, `field.default_{product,category,brand,promo_block}_page`, `tab.import_setting`, `tab.page_settings`.
  - Реально переведены также: **de**, **be**, **uk** (около 70% значений отличаются от en), **ro**, **ja** (89 ключей), **fr** (61 ключ).
  - Остальные (ar, bg, ca, cs, da, el, es, et, fa, fi, hu, id, it, kk, ko, ky, lt, lv, nb, nl, pl, pt, sk, sv, tr, vi, zh) — по сути копии английских строк (99% совпадений) без 40 новых ключей.

---

### 9. Тесты (`tests/`)
- PHPUnit, 14 файлов и 42 метода `test*`:
  - `tests/unit/models/`: Brand, Category, Measure, Offer, Product;
  - `tests/unit/item/`: Brand, Category, Measure, Offer, Product;
  - `tests/unit/collection/`: Brand, Category, Offer, Product. Например, `ProductCollectionTest` проверяет active list с учётом и без учёта `check_offer_active`, фильтры по категории, родительской категории, нескольким категориям и бренду, сортировку по ID и цене, `getOfferMinPrice` и `getOfferMaxPrice`.
- Тестов для Currency, Tax, PriceType, PromoBlock, компонентов и импорта нет.
- `phpunit.xml` подключает и тесты Toolbox (`../toolbox/tests/unit`).
- Тесты **не запускались**. Проверена только конфигурация (`phpunit --list-suites` на PHPUnit 9.6.39), см. п. 10.4.

---

### 10. Риски и наблюдения (все проверены)

#### 10.1 Миграция `update_table_offers_remove_price_field.php` падает на SQLite — подтверждено
- Колонки `price` и `old_price` в `create_table_offers.php` проиндексированы (`$obTable->index('price')`, `index('old_price')`). В `up()` миграция вызывает `$obTable->dropColumn(['price', 'old_price'])`, но индексы перед этим не удаляет.
- Как проверял: скрипт `/tmp/claude-0/s/354625925108/scratchpad/sqlite_test.php` на Laravel 12.78 из установки October и SQLite 3.45.1, in-memory. Создаётся таблица как в `create_table_offers.php`, затем вызывается `dropColumn`. Результат:
  ```
  dropColumn FAILED: SQLSTATE[HY000]: General error: 1 error in index lovata_shopaholic_offers_price_index after drop column: no such column: price (... SQL: alter table "lovata_shopaholic_offers" drop column "price")
  ```
- Последствие: на SQLite установка останавливается на версии 1.21.0, плагин не доустанавливается. На MySQL проблемы нет: текущая установка на MySQL прошла.
- Возможное исправление (не применялось): перед `dropColumn` вызвать `$obTable->dropIndex(['price']); $obTable->dropIndex(['old_price']);`.
- Для сравнения: `update_table_offers_change_quantity_field.php` (`->change()`) на том же SQLite отработал успешно.

#### 10.2 Логические замечания (по чтению кода)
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

#### 10.3 Зависимости от необязательных плагинов
- Связи `Tax.country` и `Tax.state` ссылаются на классы RainLab.Location. Без этого плагина они корректно отключаются (`TaxModelHandler`, `ExtendTaxFieldsHandler`), но таблицы связей создаются всегда.
- `CheckTableIntegrity` и `update_table_users_add_currency_field` правят чужие таблицы (`users`, `lovata_buddies_users`), только если они существуют.

#### 10.4 Тестовая инфраструктура устарела для October 4
- Каждый тестовый файл подключает `include_once __DIR__.'/../../../../toolbox/vendor/autoload.php'` и `.../../../../../../tests/PluginTestCase.php`. В October 4 файла `tests/PluginTestCase.php` в корне нет (он лежит в `modules/system/tests/PluginTestCase.php`). `phpunit --list-suites` выдаёт на это серию `PHP Warning: include_once(...): Failed to open stream` и завершается с кодом 2, хотя набор тестов перечисляет.
- `phpunit.xml` содержит атрибуты старых версий PHPUnit: `backupStaticAttributes`, `syntaxCheck`, `<filter><whitelist>`.
- При отдельном запуске в `phpunit.xml` плагина не задан `DB_CONNECTION`, поэтому тесты пошли бы в БД из `.env` (MySQL). В корневом `phpunit.xml` October задан `sqlite`, а там тесты упрутся в п. 10.1.
- Сами тесты не запускались, чтобы не трогать рабочую БД.

#### 10.5 Прочее
- Совместимость с October v4 заявлена в 1.32.3. Плагин устанавливается на October 4.4.15 (Laravel 12, MySQL), бэкенд работает, **но 5 list-компонентов падают с fatal error — см. P1 в основной части**.
- В `version.yaml` у 1.30.6 записано «Remove lazy params from product/fields config», но в `models/product/fields.yaml` секция `tabs.lazy` сейчас есть (её добавили позже или вернули). На работу это не влияет.
