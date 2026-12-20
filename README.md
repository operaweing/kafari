# Kafari

Приватний браузер на рушії Chromium (Electron).

**Що вміє**
- Блокування реклами й трекерів (Ghostery adblocker, списки оновлюються автоматично)
- Розширення Chrome: меню → «Chrome Web Store», потім «Додати» (наприклад uBlock Origin Lite, Bitwarden)
- Пошук за замовчуванням DuckDuckGo, жодної телеметрії й акаунтів
- Захищений DNS (DNS-over-HTTPS, Quad9)
- http → https автоматично; Referer обрізається до домену; DNT і Sec-GPC увімкнені
- Усі дозволи сайтів (камера, мікрофон, геолокація, сповіщення) заборонені за замовчуванням
- WebRTC не витікає локальна IP-адреса
- User-Agent без слова «Electron»
- Приватне вікно (дані видаляються при закритті), кнопка очищення даних
- Автооновлення через GitHub Releases

## Запуск для розробки
```
npm install
npm start
```

## Як випустити версію
1. Змінити `version` у `package.json` (наприклад `0.1.1`).
2. Закомітити, потім: `git tag v0.1.1 && git push --tags`
3. GitHub Actions збере Windows (`.exe` інсталятор) і Linux (`.AppImage`) і створить Release.
   Встановлені браузери самі побачать нову версію й оновляться.

Якщо репозиторій називається не `operaweing/kafari`, зміни `owner`/`repo` у `package.json` (розділ `build.publish`).

## Обмеження
- Підтримка розширень неповна: працює більшість популярних, але не всі API Chrome реалізовані.
- Windows-збірка не підписана, тому SmartScreen покаже попередження при першому запуску.
- macOS і Android не входять у цю версію.

Ліцензія: GPL-3.0-or-later. Використано MIT-код electron-chrome-extensions (див. `src/vendor/`).
