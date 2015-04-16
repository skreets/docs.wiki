###Работа с репозиторием###
`git init` - создание репы  
`git clone` - клонирование репы  
`git rm файл` - удаление файла  
`git rm -r` - удаление папки

###Работа с ветками###
`git checkout -b html origin/htm` - создаем ветку и копируем в нее то что есть на сервере в ветке  
`git branch` - список веток  
`git branch ветка`, `git checkout -b ветка` - новая ветка  
`git branch -d ветка` - удалить ветку  
`git push -u origin ветка` - пуш отдельной ветки

###Работа с коммитами###
`git add .` - добавление файлов  
`git add -p` - добавление по частям  
`git add path/to/файл` - добавляет один файл  
`git reset path/to/файл` - если добавил, но передумал  
`git show` - крайний коммит  
`git commit -v` - ???  
`git diff --cached` - ???  
`git commit --amend` - позволяет править сообщение при коммите  (выйти `:wq`, `:q!`)  
`git fetch` > `git checkout ветка` > `git stash` > `git reset --hard origin/ветка` > `git stash pop` > `git checkout master` - переместить коммит  
`git revert` - создает новый коммит, который откатывает действие другого  
`git reset HEAD~1` - убирает последний коммит из истории, все изменения возвращает в рабочий каталог  
`git log --all --decorate --graph` - вывод графика коммитов  
`git log --all --decorate --graph --oneline` - вывод коммитов в одну линию  

###Мержи###
`git merge` - мерж  
`git merge --ff-only коммит` - мерж отдельного коммита  
`git merge --no-ff` - ???

###Пуш###
`git reset --hard b3e55e`, `git push --force` - удаление пуша 1  
`git ftp push -s` - FTP выкатка
``