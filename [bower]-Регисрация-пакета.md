Создаем файл `bower.json` и в нем пишем:
```
{
  "name": "you-repo",
  "version": "0.0.1",
  "main": [
    "fixed.js",
    "style.css",
    "index.html"
  ],
  "description": "Прилипающие фиксированные блоки",
  "keywords": [
    "jquery",
    "div",
    "fixed",
    "menu",
    "skreets"
  ],
  "license": "MIT",
  "ignore": [
    "**/.*",
    "*.txt",
    "demo"
  ],
  "homepage": "https://github.com/skreets/you-repo",
  "_release": "0.0.1",
  "_resolution": {
    "type": "version",
    "tag": "0.0.1",
    "commit": "db0239e78702cd73268f8fe20feb564ab63f840f"
  },
  "_source": "git://github.com/skreets/you-repo.git",
  "_target": "~0.0.1",
  "_originalSource": "you-repo"
}
```

Далее вводим команду `bower init` и проверяем что пишет. Затем пушим `bower` и проставляем `git` - теги.
```
$ git add bower.json
$ git commit -m "Add bower.json."
$ git tag "v0.0.1"
$ git push origin --tags
```

Теперь регистрируем пакет:
```
$ bower register you-repo git://github.com/skreets/you-repo.git
```
Дальше Бовер сам будет проверять обновления пакета, главное не забывать создавать гит-тег для каждой новой версии.