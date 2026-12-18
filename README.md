# Ancients Swift

**Цены наград экспедиции в Path of Exile 2** · Expedition reward prices for Path of Exile 2

**[Скачать для Windows / Download for Windows](https://github.com/dooooog3-lang/AncientsSwift/releases/download/v2.18/AncientsSwift-2.18-win-x64.zip)** · v2.18 · x64 · ZIP · 103 MiB  
[Русский](#русский) · [English](#english) · [Все версии / All releases](https://github.com/dooooog3-lang/AncientsSwift/releases)

## Русский

Сколько стоит вся стопка наград? Откройте список и нажмите **F5**. Swift прочитает выделенную область экрана, покажет цены рядом с предметами и выделит зелёным самую дорогую стопку среди наград с актуальной ценой без предупреждений.

![Главное окно Ancients Swift 2.18](swift.png)

### Первый запуск

1. Распакуйте ZIP целиком в отдельную папку. Запустите `AncientsSwift.exe` и выберите лигу и язык игры. Отдельная установка .NET не нужна.
2. Откройте список наград в игре. Нажмите **F4**, обведите строки вместе со значками и количеством, оставив заголовок за рамкой. Нажмите **Enter**.
3. Нажмите **F5** для однократной проверки. После прокрутки или изменения списка нажмите **F5** ещё раз.
4. Нажмите на «нет цены» или текущую метку именного камня. Введите цену, выберите chaos, ex или div и нажмите «Сохранить». Ноль ставит красный ×. «Сбросить» возвращает исходную отметку. Цена запоминается для выбранной лиги и уровня на обоих языках.
5. Чтобы убрать цены, нажмите **Esc**, клавишу движения WASD или щёлкните в игре за пределами меток камней.

| Подсказка | Что означает |
| --- | --- |
| **Зелёная сумма** | Лучшая актуальная цена за стопку. Сохранённые и ручные оценки исключены из сравнения. |
| **Красный ×** | Стопка дешевле 2 ex или именной камень из списка пропуска. |
| **≈** | Сохранённая цена. |
| **Нет цены** | Данных для оценки недостаточно. Предмет может быть ценным. |

Фиолетовая «ГАМБА» отмечает случайный или редкий уникальный предмет, золотая — очень редкий. Подсказка на уникальном поясе зависит от выбранного языка игры. На русском это «ХХ или МБ?», на английском — «XX or MB».

В разделе **«Награды»** есть поиск по 324 комбинациям на русском и английском языках и таблица из 42 вариантов необработанных камней по уровням. Для некоторых именных камней в лиге Conquerors of Wraeclast заданы ручные оценки и исключения. Полный список есть в `docs/Swift.html`.

**Если строки пропущены**, проверьте язык игры и языковой модуль Windows OCR. Для русского клиента нужен русский модуль. Нажмите **F3** для диагностики и заново выделите область после смены разрешения или масштаба.

### Требования

Windows 10 (версия 2004 или новее) или Windows 11, x64. Распознавание выполняется на компьютере. Для обновления рыночных цен нужен интернет. Интерфейс программы на русском языке. Сборка без цифровой подписи, обновления скачиваются вручную.

## English

Ancients Swift shows the estimated value of each Expedition reward stack beside the list in Path of Exile 2. The interface is in Russian. The scanner supports English and Russian item names.

1. Extract the whole ZIP and run `AncientsSwift.exe`. Select the league and game language. Windows 10 (2004 or later) or Windows 11 x64 and the matching Windows OCR language pack are required. The .NET runtime is included.
2. Press **F4** and draw a box around all reward rows, including icons and counts. Leave the heading outside the box. Press **Enter**.
3. Press **F5** to scan once. Scan again after scrolling. **Esc** hides the overlay. **F3** shows detection details.
4. Click a named skill or support gem label to save a price in chaos, ex or div. Enter 0 for a red cross. Prices persist per league and level across RU and EN.

Green highlights the most valuable stack among live quotes without warnings. A red × means the stack is below 2 ex or the named gem is on the skip list. An ≈ marks a cached estimate. Some named gems have default estimates or exclusions listed in `docs/Swift.html`. Missing prices do not imply zero value.

OCR runs locally. Live quotes require internet access. This build is unsigned and updates are manual.

## Авторы и данные / Credits

Ancients Swift is an unofficial modification of [Poe Ancients Price Helper 3.16.0](https://github.com/pedro-quiterio/PoeAncientsPriceHelper/tree/b16faa82587b3605a4da67eee12bafee50ffe318) by [pedro-quiterio](https://github.com/pedro-quiterio) and contributors. Original copyright © 2026 pedro.

- [poe.ninja](https://poe.ninja/poe2) — рыночные цены и курсы валют / market prices and exchange rates
- [PoE2DB](https://poe2db.tw/us/Runeshape_Combinations) — комбинации рун / Runeshape combinations

