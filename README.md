# slicpdf — Нарезка PDF на задачи онлайн / Split PDF into Tasks Online

🌐 **Онлайн-инструмент / Live App:** [slicpdf.github.io](https://slicpdf.github.io/)

Браузерный инструмент для автоматической и ручной нарезки страниц PDF на отдельные задачи или горизонтальные фрагменты с экспортом в **PNG (ZIP-архив)** и **PDF**.

---

## Возможности (RU)

* **Автоопределение границ задач:**
  * **По номерам (текст):** распознаёт шаблоны `1.`, `1)`, `№ 1`, `Задача 1`, `Задание 1`, многоуровневую нумерацию `1.1.` и т.д.
  * **По отступам (скан):** находит начало новых заданий по красной строке или висячему номеру даже в отсканированных PDF без текстового слоя.
  * **По пустым промежуткам:** делит страницу по горизонтальным белым полосам заданной толщины.
* **Гибкая ручная разметка и горячие клавиши:**
  * **Синие линии по краям:** обрезка полей страницы или глобальные отступы сверху/снизу для всего документа.
  * **Красные линии разреза:** `Двойной клик` — добавить линию; перетаскивание — сдвинуть; `Alt (Option) + клик` — удалить.
  * **Исключение задач:** `Alt (Option) + клик` по области задачи исключает её из экспорта (повторный `Alt + клик` возвращает).
  * **Склейка перенесённых задач:** объединение первой задачи на странице с последней задачей предыдущей страницы.
  * **Маски рисунков и «Ластик»:** `Shift + выделение мышью` создаёт маску. Клик по задаче привязывает рисунок к ней (даже если рисунок находится в другой части страницы или в таблице); если задачу не выбирать (`Esc`), область работает как **«Ластик»** и закрашивается белым при экспорте. `Alt + клик` — удалить маску.
  * **История действий:** поддержка отмены и повтора (`Ctrl + Z` / `Ctrl + Y`, `Cmd + Z` / `Cmd + Shift + Z`).
* **Умный экспорт:**
  * **ZIP с PNG:** настраиваемый масштаб (DPI), повышение чёткости текста и автоматическое именование файлов по номерам задач (`_task_1.png`, `_task_2.png` и т.д.) или по порядку (`001`, `002`...).
  * **Разрезанный PDF:** каждая задача сохраняется отдельной страницей с векторным качеством исходного документа.
* **Приватность и автосохранение:** вся обработка выполняется локально в браузере без отправки файлов на сервер. Разметка и профили настроек сохраняются в `IndexedDB` на устройстве.

---

## Features (EN)

* **Automatic Task Detection:**
  * **By numbers (text layer):** detects `1.`, `1)`, `№ 1`, `Задача 1`, multi-level numbering `1.1.`, etc.
  * **By indentation (scans):** detects first-line indents or hanging numbers in scanned PDFs without a text layer.
  * **By blank gaps:** splits pages along horizontal whitespace strips of configurable height.
* **Interactive Editing & Shortcuts:**
  * **Blue crop lines:** adjust page margins individually or globally across the entire document.
  * **Red cut lines:** `Double-click` to add, drag to move, `Alt (Option) + click` to remove.
  * **Exclude tasks:** `Alt (Option) + click` a task zone to exclude it from export.
  * **Merge split tasks:** attach the top task of a page to the last task of the previous page.
  * **Figure masks & Eraser:** `Shift + drag` to select an area, then click a task to attach the figure to it; leave unlinked (`Esc`) to use it as a white **Eraser** on export. `Alt + click` to delete a mask.
  * **Undo / Redo:** `Ctrl + Z` / `Ctrl + Y` (`Cmd + Z` / `Cmd + Shift + Z`).
* **Export Options:**
  * **ZIP with PNGs:** adjustable DPI scale, text sharpening, and automatic file naming based on detected task numbers or sequential numbering.
  * **Split PDF:** exports each task as an individual cropped PDF page preserving vector quality.
* **100% Client-Side Privacy:** files never leave your device. Layouts and settings profiles are stored locally in `IndexedDB`.

---

## Технологии / Tech Stack

* Vanilla HTML / CSS / JavaScript (Single-file application)
* [PDF.js](https://mozilla.github.io/pdf.js/) — рендеринг страниц и анализ текстового слоя
* [pdf-lib](https://pdf-lib.js.org/) — векторная обрезка и сборка PDF
* [JSZip](https://stuk.github.io/jszip/) — упаковка PNG-изображений в архив

---

## Лицензия / License

Код распространяется для свободного использования и модификации **только в некоммерческих целях**. Подробнее см. в файле [LICENSE](LICENSE).
