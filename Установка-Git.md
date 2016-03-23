### Установка Git ###
1. Для скачивания git переходим по ссылке https://git-scm.com/download/win. Скачиваем в любое место на компьютере

2. Запускаем скачанный exe файл

3. Прокликиваем Next->Next->... до полной установки. !!! На этапе "Adjusting your PATH environment" выбираем 2ой пункт "Use Git from the Windows Command Promt"

4. Проверяем, что все установилось правильно.  
4.1 Заходим через "Мой Компьютер" в в любую папку, где будет находится наш проект, например, `C:\java_prog\`  
4.2 Внутри папки нажимаем правой кнопкой мыши. Должен быть подпункт "Git Bash Here". Нажимаем  
4.3 Должна открыться командная строка git  
4.4 Вводим команду `git` и нажимаем Enter  
4.5 Должно вывестись сообщение начинающееся примерно так:  
```
usage: git [--version] [--help] [-C <path>] [-c name=value]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | --no-pager] [--no-replace-objects] [--bare]
           [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           <command> [<args>]
```  

Если сообщение вывелось - все установилось **правильно**

Также необходимо последовательно выполнить команды
```
git config --global user.name "John Doe"
```
```
git config --global user.email johndoe@example.com
```
В первой вместо "John Doe" указываем свое Фамилия Имя через пробел на **английском языке**.
Во 2ой команде вместо johndoe@example.com надо указать свой email
 