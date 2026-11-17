# Коран+ (app.quranplus)

Capacitor-приложение: весь интерфейс лежит в `www/index.html`.

## Структура
- `www/` — веб-часть приложения (`index.html`, `cordova.js`, `cordova_plugins.js`)
- `capacitor.config.json` — конфиг Capacitor
- `tools/build_apk.py` — подставляет `www/index.html` в готовый APK, повышает версию и подписывает
- `android-widget/` — исходники виджета «Аят дня» (нужна сборка Android-проекта, см. `android-widget/README.md`)
- `tools/gen_verses.js` — генерирует список аятов для виджета из `www/index.html`
- `VERSION`, `CHANGELOG.md` — текущая версия и история изменений

## Сборка новой версии
1. Впишите новую версию в файл `VERSION` (например `1.0.13`) и добавьте запись в `CHANGELOG.md`.
2. Соберите (база — последний готовый APK):
```bash
pip install cryptography
python3 tools/build_apk.py --base Quran_1_0_12.apk --key signing_key.pem --cert signing_cert.pem
```
Скрипт сам берёт версию из `VERSION`, называет файл `Quran_1_0_13.apk`, записывает версию в манифест APK и в
`const APP_VER` в `www/index.html` (то, что показывается в приложении), а `versionCode` делает больше прежнего,
чтобы Android принял сборку как обновление. Версию можно задать и явно: `--version 1.1.0`.

## Подпись
Android ставит обновление только поверх APK с тем же ключом. Файлы `signing_key.pem` / `signing_cert.pem`
в репозиторий не добавлять (они в `.gitignore`), храните отдельно.
