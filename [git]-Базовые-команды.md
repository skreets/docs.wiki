###Установка###
[http://git-scm.com/downloads](http://git-scm.com/downloads) - установка `git`  
`git --version` - узнать версию пакета  
[https://github.com/cmderdev/cmder](cmder) - консоль для Windows

###Свой редактор###
` ln -s "/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" ` - шаг первый  
` git config --global core.editor "subl -n -w" ` - шаг второй  

###Конфиги###
`git config --global user.name` - указать имя пользователя  
`git config --global user.email` - указать почту пользователя  
`git config user.name` - узнать имя пользователя  
`git config user.email` - узнать почту пользователя  

###Работа с репозиторием###
`git init` - создание репы (в папке)  
`git clone` - клонирование репы  
`git rm файл` - удаление файла  
`git rm -r` - удаление папки  
`git push --force origin gh-pages` - страница смотрит на *master*  

###Работа с ветками###
`git checkout ветка` - переключиться на ветку  
`git branch` - список веток  
`git branch ветка` - создать ветку  
`git checkout -b ветка` - создать ветку и переключиться на нее  
`git branch -d ветка` - удалить ветку  
`git checkout -b test origin/test` - создать у себя ветку и слить в нее ветку сервера  
`git push -u origin ветка` - пуш новой ветки на сервер (другим показать)  

###Работа с коммитами###
`git add file_name.html` - добавление файла  
`git add .` - добавление всех файлов  
`git add -p` - добавление по частям  
`git add path/to/файл` - добавляет один файл  
`git show` - показать крайний коммит  
`git rm папка/\*.txt` — удаляются сразу все файлы txt из папки  
`git commit -v` - создание коммита (-v показывает в редакторе все изменения, которые будут в коммите)  
`git diff --cached` - изменения в добавленных файлах  
`git commit --amend` - позволяет править сообщение при коммите (лучше не делать после пуша!!!)  
`git revert номер_коммита` - создает новый коммит, который откатывает действие другого  
`git reset --hard origin/master` - удалить коммиты до `push`  
`git reset` — сбросить нафиг весь индекс  
`git reset path/to/файл` - если добавил, но передумал  
`git reset HEAD~1` - убирает последний коммит из истории, все изменения возвращает в рабочий каталог  
`git log --all --decorate --graph` - вывод графика коммитов  
`git log --all --decorate --graph --oneline` - вывод коммитов в одну линию  

###Мержи###
`git merge ветка` - мерж, надо вызывать оттуда КУДА сливаешь. "ветка" -- это ветка, ОТКУДА сливаешь  
`git merge --ff-only коммит` - это мерджит только если  

###Пуш###
`git reset --hard b3e55e`, `git push --force` - удаление пуша (лучше так не делать), вообще push --force не надо  
`git ftp push -s` - FTP выкатка  


###Раскраска###
`git config --global -e` - открываем конфиг  
```
[color]
   branch = auto
   diff = auto
   status = auto
[color "branch"]
   current = yellow reverse
   local = yellow
   remote = green
[color "diff"]
   meta = yellow bold
   frag = magenta bold
   old = red bold
   new = green bold
[color "status"]
   added = yellow
   changed = green
   untracked = cyan
```

###Bower###
`bower install` - обновить плагины