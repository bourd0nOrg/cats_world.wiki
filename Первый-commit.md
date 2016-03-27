### Первый commit ###

commit - это внесение определенных изменений в код проекта.

**Первым заданием будет добавить свой GitHub логин и имя и фамилию в файл CONTRIBUTORS.md**

Шаги:

1. Переходим через "Мой Компьютер" в папку выкаченного проекта, например `C:\java_prog\cats_world\`  

2. Правой кнопкой мыши > Git Bash Here

4. Через любой редактор файлов (например блокнот) вносим изменения в файл CONTRIBUTORS.md. Добавляем новой строчкой логин | имя | почта. Например в моем случае:  
   ```
   bourd0n | Nikita Aleksandrov | andone74@gmail.com
   ```

5. Сохраняем файл

6. Возвращаемся в открытое окно коммандной строки git

7. Проверяем, что наши изменения сохранились командой
   ```
   git status
   ```
   Должно вывестись что-то такое:
   ```
   On branch master
   Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   CONTRIBUTORS.md

   no changes added to commit (use "git add" and/or "git commit -a")
   ```
   Если не так - что-то сделали не так

8. Выполняем команду (напечатали, затем Enter):
   ```
   git add .
   ```

9. Выполняем команду
   ```
   git commit -m "Add <my_name> as contributor" 
   ```
   где <my_name> надо заменить на ваш логин или имя на английском языке.  
   Например в моем случае:
   ```
   git commit -m "Add bourd0n as contributor"  
   ```
   Должны получить примерно такой вывод:
   ```
[master fcdbb2b] Add bourd0n as contributor
 1 file changed, 1 insertion(+), 1 deletion(-)

   ```

10. Выполняем команду:
   ```
   git push -u origin master
   ```

   В ответ на это git попросит ввести ваш логин в сервисе https://github.com/:
   ```
   Username for 'https://github.com':
   ```
   Вводим логин, нажимаем Enter.  
   Далее выскочит окошко с просьбой ввести пароль в сервисе https://github.com/. Вводим и нажимаем Enter.
   После этого в командную строку должно написаться примерно так:
   ```
Counting objects: 13, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (6/6), done.
Writing objects: 100% (8/8), 761 bytes | 0 bytes/s, done.
Total 8 (delta 3), reused 0 (delta 0)
To https://github.com/andone74/cats_world.git
   52e4675..fcdbb2b  master -> master
Branch master set up to track remote branch master from origin.
   ```
Если это написалось значит все ОК, иначе лучше перепроверить шаги.

11. Заходим сюда : `https://github.com/<my_login>/cats_world/pulls`, где <my_login> - ваш логин на GitHub'e. Нажимаем зеленую кнопку "New Pull Request"

12. Скорее всего ничего менять не надо будет, но на всякий случай: выбираем `base fork=bourd0nOrg/cats_world, base=master, head fork=<my_login>/cats_world, compare=master`. Должна появится зеленая кнопка "Create Pull Request". Нажимаем

13. Немного прокручиваем вниз и еще раз нажимаем зеленую кнопку "Create Pull Request". Если она неактивна надо в поле Title ввести название вашего запроса на добавления кода (какой-то осмысленный текст)

**В результате тут: https://github.com/bourd0nOrg/cats_world/pulls должен появится в табличке строка "Add bourd0n as contributor". Если это произошло, значит вы успешно выполнили это задание! Поздравляю!**

Как раз по этим появившимся строчкам я буду понимать, кто сделал задание, а кто нет.
