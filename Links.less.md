## Подготовка к первой публикации

- [x] добавить в корень проекта `.editorconfig` [http://editorconfig.org/](http://editorconfig.org/) и убедиться, что код отформатирован по этим правилам. [Пример моего конфига](https://github.com/paulradzkov/flxgrid.css/blob/master/.editorconfig).
- [x] создать или отредактировать `package.json`
- [x] создать или отредактировать `bower.json`
- [x] проверить `.gitignore`
- [x] создать или отредактировать `.npmignore`
- [x] создать `.min` версию для релизных `css` и `js` файлов
- [x] добавить в начало каждого релизного файла комментарий с версией проекта и ссылкой на репозиторий проекта
- [x] создать или обновить `README.md`
- [x] создать **git-tag**
- [x] опубликовать в **npm** командой `npm publish`
- [x] зарегистировать в **bower** командой `bower register <my-package-name> <git-endpoint>`

## После первой публикации

- [x] добавить бэджи в `README.md` — [https://badge.fury.io](https://badge.fury.io)
- [x] добавить в `README.md` ссылки на подключаемые из CDN релизные файлы — [https://unpkg.com/](https://unpkg.com/) 

## Создание нового релиза

- [ ] обновить версию проекта в титульных комментариях загружаемых файлов
- [ ] обновить `package.json` командой `npm version 1.0.X`
- [ ] создать новый **git-tag** и обновить **changelog**
- [ ] обновить пакет командой `npm publish`

