# Сборка LEGO WeDo Catalog

Эти файлы добавляются **в корень форка** репозитория `lego-catalog`.

## 1. Куда что положить

Сохрани структуру именно так:

- `package.json` → корень репозитория
- `capacitor.config.ts` → корень репозитория
- `electron-builder.yml` → корень репозитория
- `electron/main.cjs` → создай папку `electron` в корне и положи туда файл
- `.github/workflows/build-apps.yml` → создай папку `.github/workflows` (если её нет) и положи туда файл

В итоге рядом с `index.html`, `app.js`, `app.css` должны лежать `package.json` и `capacitor.config.ts`.

## 2. Сборка через GitHub Actions

После коммита:

1. Открой вкладку **Actions** в своём форке.
2. Выбери **Build LEGO WeDo Catalog apps**.
3. Нажми **Run workflow**.
4. Дождись окончания.
5. В результате workflow будут два артефакта:
   - `lego-wedo-catalog-android` — APK;
   - `lego-wedo-catalog-windows` — Windows EXE.

Для APK нужен файл `app-debug.apk`.

## 3. Сборка по тегу

Если создать тег вида `v1.0.0` и отправить его на GitHub, workflow соберёт приложения и прикрепит их к GitHub Release.

Например:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Важное

Каталог и его локальные файлы будут упакованы внутрь приложения. Ссылки на внешние инструкции (например Google Drive), естественно, требуют интернета, если сами PDF не находятся в репозитории.
