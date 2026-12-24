# Lockrion — сайт студии

## Назначение
Lockrion — независимая студия цифровых продуктов (бренд Flexion Labs Inc., Delaware C-Corp).
Три направления: десктопные игры, нативные мобильные утилиты, эксперименты.
Слоган: Small studio. Bold ideas.
Описание: We build a desktop strategy game, mobile apps, and explore new ideas.

## Адреса
Сайт: https://lockrion.com
Почта: support@lockrion.com
GitHub: https://github.com/MaryanBog/lockrion.com
Рабочая папка: C:\Work\Lockrion\lockrion.com
Старый сайт: C:\Work\Flexian-Private\lockrion.com
Старую папку сохраняем. Историю Git не переписываем.

## Оформление
Тёмный фон (#0b0f14), бирюзовые (#00e5ff) и фиолетовые (#6c63ff) акценты.
Центральный логотип Lockrion в hero-секции, без маленького логотипа в шапке.
Компактный CSS (css/style.css), адаптация к телефону и компьютеру.
Основной язык — английский.

## Главная страница (index.html)
- Hero: логотип, слоган, кнопки «Explore the game» и «Our apps».
- Секция Game: карточка Hullhaven с баннером banner.webp.
- Секция Apps: сетка карточек OnlySex, Skirmish, CleanKit.
- Секция About Lockrion.
- Секция Contact: support@lockrion.com.
- Подвал с соцсетями (YouTube, TikTok, Instagram, X).

## Страницы проектов

### Hullhaven (hullhaven/)
Флагманская десктопная игра. Turn-based tactical sci-fi strategy, 24×24 hex-grid,
8 фракций, 57 шаттлов, редактор карт 216×216. KMP + Compose Multiplatform.
Статус: Pre-Beta, активная разработка.

### CleanKit (cleankit/)
Нативные Android-утилиты, v2.2.1, ~1.8 MB, 100% офлайн, без рекламы и трекинга.
Шесть инструментов:
- Screen Recorder (1080p, внутреннее аудио + микрофон, zero-loss trimmer).
- Smart Voice Recorder (AAC .m4a, hardware Noise Suppressor & AGC, screen-off).
- Audio Extractor, Muter & Dimmer (M4A/MP4 zero-loss, mute 0%, dim 15%).
- Hidden Android Settings (Notification History, Radio Info 4G/5G dBm, Battery, Dev Options).
- Offline Voiceover / TTS (EN/RU/ZH, Fit Video, .wav и .mp4 без перекодирования).
- Cover, Video & Photo Kit (cover grabber, zero-loss merger, mirror, EXIF cleaner, JPEG compressor).
Статус: Опубликовано, APK на GitHub Releases.

### OnlySex (onlysex/)
Приватная офлайн-игра для consenting adults (18+), 580+ challenges.
Статус: In testing, публичного скачивания пока нет.
Отдельные стили onlysex/style.css, цвета приложения:
- Фон: #12090F, поверхности: #21131B, акцент: #FF3D7F.
- Текст: #FFFFFF, вторичный текст: #B9A7B0.

### Skirmish (skirmish/)
6 карточных игр во вселенной Hullhaven (tactical battle, Blackjack, Poker, Durak, Bridge, Solitaire).
Бесплатно на Android, без рекламы и IAP.
Статус: Опубликовано.

## Инвесторская страница (investors.html)
Flexion Labs Inc. (Delaware C-Corp, File #10504612, основана 9 февраля 2026).
Founder & CEO: Maryan Bogdanov.
Authorized capital: 10,000,000 shares of Common Stock.
Секции: Investment Highlights, Flagship Project & Ecosystem (Hullhaven + CleanKit + Skirmish),
Corporate Information. Кнопка «Request Investor Deck» → mailto:support@lockrion.com.

## Политика конфиденциальности
onlysex/privacy.html — политика конфиденциальности OnlySex.
cleankit/privacy.html — политика конфиденциальности CleanKit.
Сверять с кодом перед выпуском приложения.

## Техническая основа
- Статический HTML/CSS, публикация через GitHub Pages.
- JavaScript — по необходимости (Google Analytics G-K4BTZM0NNK на главной).
- Почтовые DNS-записи сохраняем.
- Кошельки и финансовые сервисы не подключаем.

## Дальше
- Проверить скорость загрузки иконок и LCP (banner.webp предзагружается).
- Проверить мобильное отображение и ссылки всех страниц.
- Добавить страницу Hullhaven с полным описанием и скриншотами.
- Добавить страницу Skirmish с описанием и ссылками.
- Обновить статусы проектов после релизов.
- Добавить ссылки скачивания после определения способов распространения.

## Статус
Сайт опубликован через GitHub Pages на https://lockrion.com.
Главная страница и оформление одобрены.
Страницы Hullhaven, CleanKit, OnlySex, Skirmish, investors добавлены.
Политики конфиденциальности OnlySex и CleanKit добавлены и связаны со страницами приложений.
OnlySex находится в тестировании; публичного скачивания пока нет.