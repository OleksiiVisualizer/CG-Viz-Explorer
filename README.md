<div align="center">
  <h1>🚀 CG-Viz Explorer <code>v0.2.1</code></h1>
  <p>
    <b>Професійний менеджер 3D-асетів, матеріалів та текстур із прямою інтеграцією в Autodesk 3ds Max (2014–2027)</b><br>
    <i>Professional 3D Asset, Material &amp; Texture Manager for ArchViz &amp; 3D Artists</i><br>
    <i>Останнє оновлення / Last updated: 27.12.2026</i>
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

**CG-Viz Explorer (v0.2.1 від 27.12.2026)** — це сучасний та швидкий провідник для 3D-візуалізаторів, розроблений для миттєвої навігації бібліотеками 3D-моделей, матеріалів (`.mat`), HDRI-карт, текстур, IES-профілів та документів із прямою інтеграцією в **3ds Max (2014–2027)**, офлайн AI-пошуком схожих моделей по фото, експортом PDF-каталогів, фоновим пакетним рендером прев'ю та вбудованими студійними генераторами текстур.

### 🆕 Що нового у v0.2.1

* 🧠 **Вбудований AI візуальний пошук по фото (CLIP / ONNX — повністю офлайн):**
  * Пошук візуально схожих 3D-моделей, матеріалів і текстур за будь-яким референсом (перетягування, вибір файлу, вставка зі скріншота `Ctrl+V` або пошук схожих напряму з картки в галереї).
  * Вбудований індексатор бібліотеки з автоматичним визначенням заліза: максимальна швидкість на відеокартах **NVIDIA RTX (DirectML GPU)** та підтримка індексації на **CPU** на будь-якому ПК.
  * Немодальне вікно — можна повноцінно користуватися програмою під час індексації (із захистом від відкриття дублікатів вікна), швидкою зупинкою, очищенням видалених файлів, пошуком по всій бібліотеці, поточній папці або тегах, вибором кількості результатів (`20–2000`) та автоматичним збереженням усіх обраних папок і параметрів.
* 📄 **Вбудований експорт PDF-каталогів:**
  * Створення акуратних PDF-каталогів із мініатюрами та назвами файлів прямо з дерева каталогів, дерева тегів або поточного в'юпорта.
  * Гнучкі налаштування: формати `A4 / A3` (книжкова та альбомна орієнтація), світла/темна тема сторінки, вибір кількості колонок, якості фото та автостиснення під заданий ліміт у МБ.
  * Підтримка послідовного експорту по дереву підкаталогів і підтегів (в один PDF із заголовками розділів або в окремі PDF-файли для кожної підпапки/підтегу).
* 🏷️ **Оновлена навігація в дереві тегів і каталогів:**
  * У дереві тегів додано перемикач **«Відображати файли з підтегів»** та дію **«Застосувати до підтегів»** (за аналогією з деревом каталогів), а також уточнено підписи контекстного меню.
* 🔌 **Розширена підтримка 3ds Max 2014–2027:**
  * Оновлено всі скрипти інтеграції (`Listener`, `Macro`, `Smart Relink`, `Collect Assets`) для стабільної роботи на **.NET Framework 4.8**, **.NET 8** та **.NET 10 (3ds Max 2027)**.
  * Додано fallback на `Standardmaterial` у PBR-конструкторі для **3ds Max 2014–2016** та виправлено пошук `3dsmaxbatch.exe` через вкладені гілки реєстру на нестандартних дисках.
* 🔒 **Стабільність, безпека та чіткіший UI:**
  * Усунено розмиття логотипа у вікнах активації, привітання, оновлення й «Про програму» (HiDPI-рендер), виправлено краш DirectML/Pillow при паралельному AI-пошуку, покращено відображення випадаючих списків у темній і світлій темах, посилено захист ліцензування та проведено модульну реорганізацію проєкту.

### ✨ Основні можливості

* 🔌 **Пряма інтеграція з 3ds Max (2014–2027):**
  * Відправка архівів (`.zip`, `.rar`, `.7z`) та прямий мердж `.max`-файлів у активне вікно 3ds Max в один клік, із гнучкою пост-обробкою при імпорті (автогрупування, шари, центр координат, очищення камер/світла/анімацій, автоперейменування).
  * **Пакетний та інтерактивний Live-рендер 3D-прев'ю** через фоновий `3dsmaxbatch.exe` (Corona, V-Ray CPU/GPU, власні `.max`-сцени з автопошуком камер, Clay/Wireframe, 4 фони включно з альфа-каналом, адаптивний водяний знак, ETA, продовження черги та автотегування).
  * **CG-Viz Smart Relink:** менеджер текстур, `MultiTexture`, IES-профілів і проксі (*Corona, V-Ray, FStorm, Arnold, Redshift, Octane, OSL*) із таблицею `Файл | Тип | Старий шлях`, прев'ю дублікатів та підтримкою `Undo`.
  * **CG-Viz Collect Assets:** розумне сортування по папках (`Textures`, `HDRI`, `IES`, `Proxy`, `LUT`, `Materials`), ізольований збір із виділених об'єктів за `MatID`, архівація `.zip/.rar/.7z` (3 рівні стиснення), перейменування текстур, транслітерація та автозвіт `_Info.txt`.
  * Єдина категорія **`CG-Viz Explorer`** у тулбарі 3ds Max для всіх 5 інструментів та тиха автосинхронізація скриптів й іконок.
* 🧠 **AI-пошук та PDF-каталоги:**
  * Офлайн AI візуальний пошук схожих моделей, матеріалів і текстур (CLIP / ONNX, NVIDIA RTX GPU / CPU) та вбудований експорт PDF-каталогів по дереву папок, тегів або поточному в'юпорту з автостисненням.
* 🎨 **Повний цикл роботи з матеріалами (`.mat`) і текстурами:**
  * Панель-роллаут у 3ds Max для експорту матеріалів із текстурами (`Maps/`), швидкого накладання `.mat` на виділені об'єкти та 3D-рендеру прев'ю через *Corona Renderer* (*ShaderBall, Fabric, Parquet*).
  * Студійний **PBR-генератор** (7 карт, справжній **16-bit Displacement**, 4 режими прев'ю з 3D-сферою, пресети поверхонь і збірка в 3ds Max в 1 клік) та **генератор безшовних текстур Seamless Studio** (*Crop, Smooth 2-Pass, Smart Seam Min-Cut, Multiband*, 8 пресетів, перехід *«Зберегти ➔ PBR»*).
  * Пакетний оптимізатор HDRI/EXR, 360°-перегляд панорам із регулюванням експозиції, HD-рендер IES-профілів, конвертер зображень із підтримкою кириличних шляхів та вбудований перегляд/редагування документів (PDF, DOCX, DOC, RTF, TXT).
* 🗂️ **Розумна організація бібліотеки:**
  * Мульти-в'юпорт (**1 / 2 / 4 панелі**), мультипроєктний підбір (**Project Kit 🎯** з автоочисткою при виході), вкладка **Улюблене (⭐)**, дерево папок і тегів із 3D-емодзі та 138 PNG-іконками, перемикачами підпапок/підтегів, лічильниками файлів, швидким переходом до розташування файлу в каталозі, переприв'язкою переміщених каталогів і гарячими клавішами незалежно від розкладки (`Space`, `F`, `P`, `T`, `Ctrl+F`, `Ctrl+C`).
  * Автоматичне зв'язування `.max`, архівів і `.mat`-файлів із прев'ю, бейджі форматів на картках, виявлення непарних файлів (⚠️) та зручний Drag & Drop.
* 🖥️ **Сучасний інтерфейс:**
  * Темна (Dark) і світла (Light) теми оформлення, плавні анімації інтерфейсу та Toast-сповіщення, повна українська та англійська локалізація, вбудовані аудіо/відеоплеєри та фонова система автооновлення через GitHub.

---

## 🔑 Ліцензування та Підтримка

* 🎁 **Отримання ліцензії (відкрите тестування):** До **01.06.2027** ліцензійний ключ видається **безкоштовно на 6 місяців** (**1 ключ на 1 Telegram-акаунт**, активація до 2 ПК). Щоб отримати доступ, перейдіть у бот [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT), натисніть кнопку **«💬 Техпідтримка»** та напишіть повідомлення. Через цього ж бота можна прив'язати ключ, перевіряти статус ліцензії, скидати пристрої та завантажувати актуальну версію.
* 📢 **Офіційний Telegram-канал (новини, оновлення, релізи):** [t.me/CG_Viz_Explorer](https://t.me/CG_Viz_Explorer)
* 💬 **Чат спільноти (обговорення, відгуки та пропозиції):** [t.me/CG_VIZ_Explorer_Chat](https://t.me/CG_VIZ_Explorer_Chat)
* 🤖 **Telegram-бот (отримання ключа, керування ліцензією, скидання ПК та техпідтримка):** [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT)

---

## 🇬🇧 English Overview

**CG-Viz Explorer (v0.2.1 — Dec 27, 2026)** is a high-performance asset manager designed for 3D artists and architectural visualizers. It streamlines organizing 3D models, `.mat` libraries, PBR textures, IES lights, documents, and HDRI maps while providing a direct bridge to **Autodesk 3ds Max (2014–2027)**, offline AI visual similarity search, built-in PDF catalog export, a headless batch & live 3D preview renderer, and studio texture generators.

### 🆕 What's New in v0.2.1

* 🧠 **Built-in Offline AI Visual Search (CLIP / ONNX):**
  * Find visually similar 3D models, materials, and textures by reference image (Drag & Drop, file picker, clipboard screenshot paste `Ctrl+V`, or directly from any gallery card).
  * Built-in library indexer with automatic hardware detection: maximum indexing speed on **NVIDIA RTX GPUs (DirectML)** plus full **CPU** support on any PC.
  * Non-modal window (continue working in the app while indexing, with single-instance protection), responsive stop/cleanup of deleted entries, scope filtering (entire library, current folder, or tags), selectable result limit (`20–2000`), and persistent folder/filter preferences.
* 📄 **Built-in PDF Catalog Exporter:**
  * Export clean PDF catalogs with thumbnails and filenames directly from the folder tree, tag tree, or active viewport.
  * Configurable page size & orientation (`A4 / A3`, Portrait/Landscape), Dark/Light page themes, column count, image quality, and automatic file-size compression to a target MB limit.
  * Ordered hierarchical export across subfolders and subtags (combined into one sectioned PDF or split into separate PDFs per subfolder/subtag).
* 🏷️ **Enhanced Tag & Folder Tree Controls:**
  * Added **Show files from subtags** and **Apply to subtags** options to the tag tree context menu (matching folder tree behavior), along with refined subfolder context labels.
* 🔌 **Expanded Autodesk 3ds Max 2014–2027 Support:**
  * Updated all 3ds Max scripts (`Listener`, `Macro`, `Smart Relink`, `Collect Assets`) with safe `.NET` assembly preloading for **.NET Framework 4.8**, **.NET 8**, and **.NET 10 (3ds Max 2027)**.
  * Added `Standardmaterial` fallback in the PBR material builder for **3ds Max 2014–2016** and fixed nested Registry discovery of `3dsmaxbatch.exe` on non-default drives.
* 🔒 **Stability, Security & Crisp HiDPI UI:**
  * Replaced blurry 16px ICO logos with crisp HiDPI rounded logos across Activation, Welcome, Update, and About dialogs, fixed DirectML/Pillow thread-safety crash during concurrent AI search & indexing, fixed QComboBox popup styling in Dark/Light themes, hardened license validation, and reorganized the codebase into clean modules.

### ✨ Key Features

* 🔌 **One-Click 3ds Max Bridge (2014–2027):** Unpack archives (`.zip`, `.rar`, `.7z`) or merge `.max` files directly into your active 3ds Max session with post-import cleanup; **Batch & Live 3D Preview Renderer** via `3dsmaxbatch.exe` (Corona, V-Ray CPU/GPU, custom `.max` scenes with camera scanning, Clay/Wireframe, 4 backgrounds including alpha transparency, adaptive watermark, ETA & auto-tagging); **CG-Viz Smart Relink** (`File | Type | Old Path` table, *Corona, V-Ray, FStorm, Arnold, Redshift, Octane, OSL*, `MultiTexture`, IES & proxies, duplicate picker); **CG-Viz Collect Assets** (smart folder sorting, `MatID`-accurate selected-objects isolation, `.zip/.rar/.7z` archiver with compression presets, texture renaming, transliteration, auto `_Info.txt`); and a unified **`CG-Viz Explorer`** toolbar category for all 5 tools.
* 🧠 **AI Visual Search & PDF Catalogs:** Offline CLIP/ONNX visual similarity search (NVIDIA RTX GPU / CPU) and built-in PDF catalog exporter for folders, tags, and viewports with automatic compression.
* 🎨 **Full Material (`.mat`) & Texture Suite:** Built-in 3ds Max rollout to fetch/apply `.mat` libraries and render studio previews via *Corona Renderer* (*ShaderBall, Fabric, Parquet*), paired with the **Studio PBR Map Generator** (7 maps, true 16-bit Displacement, 3D Sphere preview, one-click 3ds Max material assembly), **Seamless Texture Studio** (*Crop, Smooth 2-Pass, Smart Seam Min-Cut, Multiband*, 8 presets, one-click *Save ➔ PBR*), batch image converter with Unicode path support, HDRI resizer & 360° panorama viewer with exposure control, IES photometric viewer, and built-in document viewers/editors (PDF, DOCX, DOC, RTF, TXT).
* 🗂️ **Smart Library Organization:** Multi-viewport layouts (**1 / 2 / 4 panes**), multi-project **Project Kit (🎯)** with per-project auto-clear on exit, **Favorites (⭐)**, folder and multi-level tag trees with 3D emojis + 138 PNG icons, subfolder/subtag toggles and optional item counters, animated **Locate in Catalog**, moved-folder relinking, layout-independent hotkeys (`Space`, `F`, `P`, `T`, `Ctrl+F`, `Ctrl+C`), automatic preview pairing, format badges, orphan file detection (⚠️), and seamless Drag & Drop.
* 🖥️ **Modern Interface:** Dark & Light themes, smooth UI animations & toast notifications, full Ukrainian & English localization, built-in audio/video players, and background GitHub auto-updates.

### 🔗 Official Links & Licensing

* 🎁 **Free Test License:** Until **01.06.2027**, licenses are issued **free for 6 months** (**1 key per Telegram account**, up to 2 PCs). To request your key, open [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT), tap **«💬 Техпідтримка»** (Support), and send a message. You can also bind your key, check license status, reset bound PCs, and download the latest version right in the bot.
* 📢 **Telegram Channel:** [t.me/CG_Viz_Explorer](https://t.me/CG_Viz_Explorer)
* 💬 **Community Chat:** [t.me/CG_VIZ_Explorer_Chat](https://t.me/CG_VIZ_Explorer_Chat)
* 🤖 **License & Support Bot:** [@CG_VIZ_Explorer_BOT](https://t.me/CG_VIZ_Explorer_BOT)

<img width="1024" height="1024" alt="CG_Viz_icon" src="https://github.com/user-attachments/assets/67a611b4-c02f-40f0-9418-1d8b86244623" />
