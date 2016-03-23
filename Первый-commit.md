### Первый commit ###

commit - это внесение определенных изменений в код проекта.

**Первым заданием будет добавить свой GitHub логин и имя и фамилию в файл CONTRIBUTORS.md**

Шаги:

1. Переходим через "Мой Компьютер" в папку выкаченного проекта, например `C:\java_prog\cats_world\`  

2. Правой кнопкой мыши > Git Bash Here

3. В появившемся окне командной строки вводим команды:
    ```
    git checkout -b add_contr_<my_name>
    ```
    где вместо <my_name> должно быть ваше имя или логин **на английском языке без пробелов (вместо пробелов используем _ )**. Например в моем случае (далее будем рассматривать на нем - вам нужно будет заменять везде bourd0n на <my_name> :
    ```
    git checkout -b add_contr_bourd0n
    ```
    В результате должны увидеть сообщение:
    ```
    Switched to a new branch 'add_contr_bourd0n'
    ```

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
   On branch add_contr_bourd0n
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
   [add_contr_bourd0n 76a7f5e] Add bourd0n as contributor
 1 file changed, 2 insertions(+)
   ```

10. Выполняем команду:
   ```
   git push -u origin add_contr_<my_name>
   ```
   где вместо <my_name> подставляем думаю уже поняли что :)
   Например в моем случае:
   ```
   git push -u origin add_contr_bourd0n
   ```
   В ответ на это git попросит ввести ваш логин в сервисе https://github.com/:
   ```
   Username for 'https://github.com':
   ```
   Вводим логин, нажимаем Enter.  
   Далее выскочит окошко с просьбой ввести пароль в сервисе https://github.com/. Вводим и нажимаем ОК.
   После этого в командную строку должно написаться примерно так:
   ```
   Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 319 bytes | 0 bytes/s, done.
Total 3 (delta 1), reused 0 (delta 0)
To https://github.com/bourd0n/cats_world.git
 * [new branch]      add_contr_bourd0n -> add_contr_bourd0n
Branch add_contr_bourd0n set up to track remote branch add_contr_bourd0n from origin.
   ```
Если это написалось значит все ОК, иначе лучше перепроверить шаги.

11. Заходим сюда : https://github.com/bourd0n/cats_world/pulls. Нажимаем зеленую кнопку "New Pull Request"

12. Выбираем base=master, compare=add_contr_<my_name>. Должна появится зеленая кнопка "Create Pull Request". Нажимаем

13. Немного прокручиваем вниз и еще раз нажимаем зеленую кнопку "Create Pull Request"

**В результате тут: https://github.com/bourd0n/cats_world/pulls должен появится в табличке строка "Add bourd0n as contributor". Если это произошло, значит вы успешно выполнили это задание! Поздравляю!**

Как раз по этим появившимся строчкам я буду понимать, кто сделал задание, а кто нет.
