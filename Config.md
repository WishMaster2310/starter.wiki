| ключ | тип | описание |
|--|--|--|
|  devStatic | `string` | путь до статики (`/public`) |
|  buildStatic | `string` | путь до статики в билде (`/`)|
|  dpe | `boolean` | Сборка для платформы DPE |
|  commonData | `string[]` | Имена json файлов, которые будут подключены ко всем компилируемым шаблонам в объекте `common` |
|  defaultLayout | `string` | Лэйаут по умолчанию |
|  contentOnly | `boolean` | Собирать только контент страницы, без лейаута |
|  assetsHash | `boolean` | Добавлять или нет рандомный хеш к путям файлов |
|  showPageList | `boolean` | Показывать список страниц |
|  themeColor | `string` | Цвет бара на мобильных (мета-тег) |
|  buildIgnorePaths | `string[]` | Массив путей относительно папки public которые не должны попасть в билд директорию |
|  restartTriggerFiles | `string[]` | Массив путей относительно корня которые инициируют перезапуск Express сервера (например, компиляция шаблонов) |
|  reloadTriggerFiles | `string[]` | Массив путей относительно корня которые триггерят обновление страницы (напрмиер, компиляция стилей или скриптов) |
|  tasks | `array` | конфиги для галп-тасков. [Смотри здесь](https://github.com/WishMaster2310/starter/wiki/Gulp_Tasks) |
|  pages | `array` | конфиги для страниц. [Смотри здесь](https://github.com/WishMaster2310/starter/wiki/Pages) |
