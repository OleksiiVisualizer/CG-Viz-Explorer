<div align="center">
  <h1>🚀 CG-Viz Explorer <code>v0.2.3</code></h1>
  <p>
    <b>Професійний менеджер 3D-асетів, матеріалів та текстур із прямою інтеграцією в Autodesk 3ds Max (2014–2027)</b><br>
    <i>Professional 3D Asset, Material &amp; Texture Manager for ArchViz &amp; 3D Artists</i><br>
    <i>Останнє оновлення / Last updated: 31.12.2026</i>
  </p>
  <p>
    <a href="#-про-програму">🇺🇦 Українська</a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="#-english-overview">🇬🇧 English</a>
  </p>
  <p>
    <a href="https://t.me/CG_Viz_Explorer"><img src="https://img.shields.io/badge/Telegram_Channel-@CG__Viz__Explorer-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Channel"></a>
    <a href="https://t.me/CG_VIZ_Explorer_BOT"><img src="https://img.shields.io/badge/Support_Bot-@CG__VIZ__Explorer__BOT-0088cc?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot"></a>
    <a href="https://t.me/CG_VIZ_Explorer_BOT"><img src="https://img.shields.io/badge/Free_License-6_Months_(until_01.06.2027)-2EA44F?style=for-the-badge" alt="Free License 6 Months"></a>
    <img src="https://img.shields.io/badge/Platform-Windows_10%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11">
  </p>
</div>

---

> 🎁 **БЕЗКОШТОВНИЙ ТЕСТОВИЙ ДОСТУП / FREE 6-MONTH TEST LICENSE:**  
> До **01.06.2027** ліцензія **CG-Viz Explorer** видається **безкоштовно на пів року (6 місяців)** для відкритого тестування — **1 ключ на 1 Telegram-акаунт** (до 2 ПК на один ключ).  
> **Як отримати ключ:** перейдіть у бот [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT) → натисніть кнопку **«💬 Техпідтримка»** → напишіть повідомлення, що бажаєте отримати доступ на тестування.  
> *Until **01.06.2027**, **CG-Viz Explorer** licenses are issued **free for 6 months** for testing — **1 key per Telegram account** (up to 2 PCs). To get a key, open [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT), tap **«💬 Техпідтримка»** (Support), and send a request message.*

---

## 🇺🇦 Про програму

**CG-Viz Explorer (v0.2.3 від 31.12.2026)** — це сучасний та швидкий провідник для 3D-візуалізаторів, розроблений для миттєвої навігації бібліотеками 3D-моделей, матеріалів (`.mat`), HDRI-карт, текстур, IES-профілів та документів із прямою інтеграцією в **3ds Max (2014–2027)**, офлайн AI-пошуком схожих моделей по фото, експортом PDF-каталогів, фоновим пакетним рендером прев'ю та вбудованими студійними генераторами текстур.

### 🆕 Що нового у v0.2.3

* ⚡ **Виправлено зависання при старті на великих рекурсивних папках:**
  * Прибрано синхронний `os.walk` із головного GUI-потоку під час відкриття папки з режимом «Усі підпапки». Тепер `QFileSystemWatcher` підключається суто з RAM після завершення фонового сканування (до 32 папок у межах одного слота хендлів Win32) — вікно відкривається миттєво.
* ⌨️ **Власні гарячі клавіші (30 швидких дій):**
  * Додано окрему вкладку **«Гарячі клавіші»** у налаштуваннях із групуванням (галерея/оверлей, навігація/вікна, інструменти), пошуком, миттєвим перехопленням клавіш незалежно від розкладки **EN/UK**, перевіркою конфліктів та індивідуальним/загальним скиданням.
  * Змінені комбінації одразу синхронізуються в усіх меню, кнопках, підказках та вікні «Про програму» без перезапуску.
* 🔄 **Живе автооновлення папок і фіксація позиції в'юпорта:**
  * Відкрита папка (включно з режимом «Усі підпапки») тепер автоматично відстежує додані й видалені файли на диску **без ручного `F5`**, без миготіння та без `LoadingOverlay`.
  * Повзунок скролу прив'язується до **опорної видимої картинки**: навіть при додаванні файлів вище екрана вона залишається на тому самому місці, а при появі нового парного `.jpg/.png` поруч із `.max` чи архівом прев'ю підтягується автоматично.
* 📁 **Перейменування папок та плавне пакетне переміщення:**
  * Додано перейменування кореневих папок і підпапок (`ПКМ → ✏️ Перейменувати папку` або **`F2`**) із безпечним звільненням Win32-хендлів, підтримкою зміни регістру на NTFS та автоматичним оновленням дерева, кольорів, тегів, улюбленого, проєктів і AI-індексу.
  * Переміщення й копіювання великої кількості файлів (зокрема Drag & Drop у в'юпорти) переведено у фоновий потік, а SQLite-база AI-пошуку оновлюється пакетом за лічені мілісекунди через нові індекси.
* 🏷️ **Адаптивні бейджі тегів на картках та оверлей без моргання:**
  * Кількість кольорових пігулок тегів на картках у галереї автоматично підлаштовується під поточний масштаб/ширину картки (від `Тег… (+N)` на малих до повного ряду тегів на великих).
  * Усунено миготіння зображення при відкритті та перемиканні файлів у повноекранному оверлеї перегляду.
* 💽 **Розширений «Дисковий Кеш» і швидший запуск:**
  * У вкладці **«Дисковий Кеш»** тепер окремо відображаються й очищаються: **мініатюри та ескізи**, **база AI-індексу** (`visual_search.db` з `VACUUM` для реального звільнення місця) та **ONNX-моделі CLIP**. Очищення мініатюр більше не видаляє AI-індекс.
  * Оптимізовано збірку (вилучено зайві ML-залежності з білда) та відкладено важкі імпорти на старті — програма відкривається значно швидше.

### ✨ Основні можливості

* 🔌 **Пряма інтеграція з 3ds Max (2014–2027):**
  * Відправка архівів (`.zip`, `.rar`, `.7z`) та прямий мердж `.max`-файлів у активне вікно 3ds Max в один клік, із гнучкою пост-обробкою при імпорті (автогрупування, шари, центр координат, очищення камер/світла/анімацій, автоперейменування).
  * **Пакетний та інтерактивний Live-рендер 3D-прев'ю** через фоновий `3dsmaxbatch.exe` (Corona, V-Ray CPU/GPU, власні `.max`-сцени з автопошуком камер, Clay/Wireframe, 4 фони включно з альфа-каналом, адаптивний водяний знак, ETA, продовження черги та автотегування).
  * **CG-Viz Smart Relink:** менеджер текстур, `MultiTexture`, IES-профілів і проксі (*Corona, V-Ray, FStorm, Arnold, Redshift, Octane, OSL*) із таблицею `Файл | Тип | Старий шлях`, прев'ю дублікатів та підтримкою `Undo`.
  * **CG-Viz Collect Assets:** розумне сортування по папках (`Textures`, `HDRI`, `IES`, `Proxy`, `LUT`, `Materials`), ізольований збір із виділених об'єктів за `MatID`, архівація `.zip/.rar/.7z` (3 рівні стиснення), перейменування текстур, транслітерація та автозвіт `_Info.txt`.
  * Єдина категорія **`CG-Viz Explorer`** у тулбарі 3ds Max для всіх 5 інструментів та тиха автосинхронізація скриптів й іконок.
* 🧠 **AI-пошук та PDF-каталоги:**
  * Офлайн AI візуальний пошук схожих моделей, матеріалів і текстур (CLIP / ONNX, NVIDIA RTX GPU / CPU, ліміт `20–2000`, немодальний індексатор, окреме керування кешем та моделями) та вбудований експорт PDF-каталогів по дереву папок, тегів або поточному в'юпорту з автостисненням.
* 🎨 **Повний цикл роботи з матеріалами (`.mat`) і текстурами:**
  * Панель-роллаут у 3ds Max для експорту матеріалів із текстурами (`Maps/`), швидкого накладання `.mat` на виділені об'єкти та 3D-рендеру прев'ю через *Corona Renderer* (*ShaderBall, Fabric, Parquet*).
  * Студійний **PBR-генератор** (7 карт, справжній **16-bit Displacement**, 4 режими прев'ю з 3D-сферою, пресети поверхонь і збірка в 3ds Max в 1 клік) та **генератор безшовних текстур Seamless Studio** (*Crop, Smooth 2-Pass, Smart Seam Min-Cut, Multiband*, 8 пресетів, перехід *«Зберегти ➔ PBR»*).
  * Пакетний оптимізатор HDRI/EXR, 360°-перегляд панорам із регулюванням експозиції, HD-рендер IES-профілів, конвертер зображень із підтримкою кириличних шляхів та вбудований перегляд/редагування документів (PDF, DOCX, DOC, RTF, TXT).
* 🗂️ **Розумна організація бібліотеки:**
  * Мульти-в'юпорт (**1 / 2 / 4 панелі**), мультипроєктний підбір (**Project Kit 🎯** з автоочисткою при виході), вкладка **Улюблене (⭐)**, дерево папок і тегів із 3D-емодзі та 138 PNG-іконками, адаптивними бейджами тегів на картках, перемикачами підпапок/підтегів, лічильниками файлів, перейменуванням папок (`F2`), живим автооновленням відкритої папки з фіксацією скролу, швидким переходом у каталог, переприв'язкою переміщених каталогів і **30 налаштовуваними гарячими клавішами** незалежно від розкладки.
  * Автоматичне зв'язування `.max`, архівів і `.mat`-файлів із прев'ю, бейджі форматів на картках, виявлення непарних файлів (⚠️) та неблокуючий Drag & Drop.
* 🖥️ **Сучасний інтерфейс:**
  * Темна (Dark) і світла (Light) теми оформлення, плавні анімації інтерфейсу, повноекранний перегляд без моргання та Toast-сповіщення, повна українська та англійська локалізація, вбудовані аудіо/відеоплеєри, роздільний моніторинг дискового й AI-кешу та фонова система автооновлення через GitHub.

---

## 🔑 Ліцензування та Підтримка

* 🎁 **Отримання ліцензії (відкрите тестування):** До **01.06.2027** ліцензійний ключ видається **безкоштовно на 6 місяців** (**1 ключ на 1 Telegram-акаунт**, активація до 2 ПК). Щоб отримати доступ, перейдіть у бот [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT), натисніть кнопку **«💬 Техпідтримка»** та напишіть повідомлення. Через цього ж бота можна прив'язати ключ, перевіряти статус ліцензії, скидати пристрої та завантажувати актуальну версію.
* 📢 **Офіційний Telegram-канал (новини, оновлення, релізи):** [t.me/CG_Viz_Explorer](https://t.me/CG_Viz_Explorer)
* 💬 **Чат спільноти (обговорення, відгуки та пропозиції):** [t.me/CG_VIZ_Explorer_Chat](https://t.me/CG_VIZ_Explorer_Chat)
* 🤖 **Telegram-бот (отримання ключа, керування ліцензією, скидання ПК та техпідтримка):** [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT)

---

## 🇬🇧 English Overview

**CG-Viz Explorer (v0.2.3 — Dec 31, 2026)** is a high-performance asset manager designed for 3D artists and architectural visualizers. It streamlines organizing 3D models, `.mat` libraries, PBR textures, IES lights, documents, and HDRI maps while providing a direct bridge to **Autodesk 3ds Max (2014–2027)**, offline AI visual similarity search, built-in PDF catalog export, a headless batch & live 3D preview renderer, and studio texture generators.

### 🆕 What's New in v0.2.3

* ⚡ **Fixed Startup Freeze on Large Flattened Folders:**
  * Removed synchronous `os.walk` from the main GUI thread when opening folders with *All subfolders* enabled. `QFileSystemWatcher` now binds purely from RAM after the background scan finishes (up to 32 folders within a single Win32 handle slot), so the main window opens immediately.
* ⌨️ **Customizable Hotkeys (30 Quick Actions):**
  * Added a dedicated **Hotkeys** tab in Settings with grouped actions (gallery/overlay, navigation/windows, tools), search filter, layout-independent **EN/UK** key capture, conflict detection/resolution, and individual or global reset.
  * Changes apply live across all menus, tooltips, buttons, and the About dialog without restarting.
* 🔄 **Live Folder Auto-Sync & Pinned Viewport Scroll:**
  * Open folders (including recursive *All subfolders* mode) now detect added and deleted files automatically **without pressing `F5`**, without flicker, and without showing the loading overlay.
  * Scrolling is anchored to the **visible reference card**: even when new files appear above the viewport, the image stays pinned at the exact same vertical position, and newly added sidecar `.jpg/.png` previews invalidate stale `.max`/archive placeholders automatically.
* 📁 **Folder Rename & Non-Blocking Batch Moves:**
  * Added folder renaming for both root and nested folders (`RMB → ✏️ Rename Folder` or **`F2`**) with safe Win32 handle release, NTFS case-only rename support, and full remapping of tree nodes, colors, tags, favorites, Project Kits, and the AI index.
  * Batch file moves/copies (including viewport Drag & Drop) now run asynchronously in a background worker thread, backed by indexed batch SQLite updates for instant AI index remapping.
* 🏷️ **Adaptive Tag Pills & Flicker-Free Preview Overlay:**
  * Gallery cards dynamically render as many colored tag pills as fit the current zoom level and card width (compact `Tag… (+N)` on small cards, full row on large cards).
  * Fixed image flicker when opening or switching assets in the fullscreen preview overlay.
* 💽 **Enhanced Disk Cache & Faster Startup:**
  * The **Disk Cache** tab now separately reports and manages **Thumbnails & Previews**, the **AI Index DB** (`visual_search.db` with `VACUUM` space reclamation), and **CLIP ONNX Models**; clearing thumbnails no longer deletes the AI index.
  * Optimized EXE packaging (excluded unused ML dependencies) and deferred heavy startup imports for noticeably faster launch times.

### ✨ Key Features

* 🔌 **One-Click 3ds Max Bridge (2014–2027):** Unpack archives (`.zip`, `.rar`, `.7z`) or merge `.max` files directly into your active 3ds Max session with post-import cleanup; **Batch & Live 3D Preview Renderer** via `3dsmaxbatch.exe` (Corona, V-Ray CPU/GPU, custom `.max` scenes with camera scanning, Clay/Wireframe, 4 backgrounds including alpha transparency, adaptive watermark, ETA & auto-tagging); **CG-Viz Smart Relink** (`File | Type | Old Path` table, *Corona, V-Ray, FStorm, Arnold, Redshift, Octane, OSL*, `MultiTexture`, IES & proxies, duplicate picker); **CG-Viz Collect Assets** (smart folder sorting, `MatID`-accurate selected-objects isolation, `.zip/.rar/.7z` archiver with compression presets, texture renaming, transliteration, auto `_Info.txt`); and a unified **`CG-Viz Explorer`** toolbar category for all 5 tools.
* 🧠 **AI Visual Search & PDF Catalogs:** Offline CLIP/ONNX visual similarity search (NVIDIA RTX GPU / CPU, `20–2000` result limit, non-modal background indexer, dedicated cache/model controls) and built-in PDF catalog exporter for folders, tags, and viewports with automatic compression.
* 🎨 **Full Material (`.mat`) & Texture Suite:** Built-in 3ds Max rollout to fetch/apply `.mat` libraries and render studio previews via *Corona Renderer* (*ShaderBall, Fabric, Parquet*), paired with the **Studio PBR Map Generator** (7 maps, true 16-bit Displacement, 3D Sphere preview, one-click 3ds Max material assembly), **Seamless Texture Studio** (*Crop, Smooth 2-Pass, Smart Seam Min-Cut, Multiband*, 8 presets, one-click *Save ➔ PBR*), batch image converter with Unicode path support, HDRI resizer & 360° panorama viewer with exposure control, IES photometric viewer, and built-in document viewers/editors (PDF, DOCX, DOC, RTF, TXT).
* 🗂️ **Smart Library Organization:** Multi-viewport layouts (**1 / 2 / 4 panes**), multi-project **Project Kit (🎯)** with per-project auto-clear on exit, **Favorites (⭐)**, folder and multi-level tag trees with 3D emojis + 138 PNG icons, adaptive card tag pills, subfolder/subtag toggles and optional item counters, folder rename (`F2`), live folder auto-sync with anchored scroll preservation, animated **Locate in Catalog**, moved-folder relinking, **30 customizable layout-independent hotkeys**, automatic preview pairing, format badges, orphan file detection (⚠️), and non-blocking Drag & Drop.
* 🖥️ **Modern Interface:** Dark & Light themes, smooth UI animations, flicker-free fullscreen preview overlay & toast notifications, full Ukrainian & English localization, built-in audio/video players, separate disk/AI cache management, and background GitHub auto-updates.

### 🔗 Official Links & Licensing

* 🎁 **Free Test License:** Until **01.06.2027**, licenses are issued **free for 6 months** (**1 key per Telegram account**, up to 2 PCs). To request your key, open [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT), tap **«💬 Техпідтримка»** (Support), and send a message. You can also bind your key, check license status, reset bound PCs, and download the latest version right in the bot.
* 📢 **Telegram Channel:** [t.me/CG_Viz_Explorer](https://t.me/CG_Viz_Explorer)
* 💬 **Community Chat:** [t.me/CG_VIZ_Explorer_Chat](https://t.me/CG_VIZ_Explorer_Chat)
* 🤖 **License & Support Bot:** [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT)

<img width="1024" height="1024" alt="CG_Viz_icon" src="https://github.com/user-attachments/assets/67a611b4-c02f-40f0-9418-1d8b86244623" />
