# Report Lab1
## 1. Зареєструватись в системі під обліковим записом.

![alt text](<Screenshot 2026-12-17 124131.png>)
---

## 2. Використовуючи команду passwd, змінити пароль. Вивчити основні параметри команди. Який системний файл вона змінює?
### Рiшення
Команда змінює файл /etc/shadow. У ньому зберігаються хеші паролів і параметри їх терміну дії.
```
student@CsnKhai:~$ sudo cat /etc/shadow
root:$6$CzJzMWai$iZUZDLhkI6SzO/072QM0IKVGDQLGuQfibwUjJQN9GKNUIzrPY.GI8RrQx4ElZ4y42tEPdWOJJgseTPwLd2t/71:16693:0:99999:7:::
daemon:*:16693:0:99999:7:::
bin:*:16693:0:99999:7:::
sys:*:16693:0:99999:7:::
sync:*:16693:0:99999:7:::
games:*:16693:0:99999:7:::
man:*:16693:0:99999:7:::
lp:*:16693:0:99999:7:::
mail:*:16693:0:99999:7:::
news:*:16693:0:99999:7:::
uucp:*:16693:0:99999:7:::
proxy:*:16693:0:99999:7:::
www-data:*:16693:0:99999:7:::
backup:*:16693:0:99999:7:::
list:*:16693:0:99999:7:::
irc:*:16693:0:99999:7:::
gnats:*:16693:0:99999:7:::
nobody:*:16693:0:99999:7:::
libuuid:!:16693:0:99999:7:::
syslog:*:16693:0:99999:7:::
messagebus:*:16693:0:99999:7:::
sshd:*:16693:0:99999:7:::
student:$6$P4asWwnP$aSjO1E/eDpsb7Pf7.ZXrehlFZJcrMvzOee.SgSicsMxwLa/t2QqFbUt0wPXdofNNk7uEy48zuQzgKZqO2kRCo/:20732:0:99999:7:::
student@CsnKhai:~$
```

А також читає файл /etc/passwd у якому зберігаєтся базова інформація про всі облікові записи користувачів системи.
```
student@CsnKhai:~$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/var/run/ircd:/usr/sbin/nologin
gnats:x:41:41:Gnats Bug-Reporting System (admin):/var/lib/gnats:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
libuuid:x:100:101::/var/lib/libuuid:
syslog:x:101:104::/home/syslog:/bin/false
messagebus:x:102:105::/var/run/dbus:/bin/false
sshd:x:103:65534::/var/run/sshd:/usr/sbin/nologin
student:x:1000:1000:Student KhAI,,,:/home/student:/bin/bash
```

---

## 3. Визначити користувачів, зареєстрованих у системі, і які команди вони виконують. Яку додаткову інформацію можна отримати при виконанні команди?
### Рiшення
```
student@CsnKhai:~$ w
 12:22:06 up  1:36,  2 users,  load average: 0.00, 0.01, 0.05
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
student  tty1                      10:45    1:36m  0.02s  0.01s -bash
student  pts/0    khlebusus.fritz. 10:47    1.00s  0.02s  0.00s w
student@CsnKhai:~$
```
Команда w виводить нам таблицю з якої ми можемо побачити, що у системі зареєстровано два користувачі. Першим є локальний користувач, це лише оболонка, наш VirtualBox, там не було виконано ніяких команд. Другим користувачем є мережевий вхід, він зараз виконує команду w.

Окрім користувачів та виконуваних команд ми також можемо побачити час сессії, середнє навантаження, процессорний час, адреси віддалених хостів та типи терміналів.

---

## 4. Змінити особисту інформацію.
### Рiшення
За допомогою команди finger student ми можемо передивитися особисту інформацію про користувача.
```
student@CsnKhai:~$ finger student
Login: student                          Name: Student KhAI
Directory: /home/student                Shell: /bin/bash
On since Tue Oct  6 10:45 (UTC) on tty1    2 hours 1 minute idle
     (messages off)
On since Tue Oct  6 10:47 (UTC) on pts/0 from khlebusus.fritz.box
   4 seconds idle
No mail.
No Plan.
```

Далі, використовуючи команду chfn, я змінюю номер кімнати та номери телефонів.
``` 
student@CsnKhai:~$ chfn student
Password:
Changing the user information for student
Enter the new value, or press ENTER for the default
        Full Name: Student KhAI
        Room Number []: 15
        Work Phone []: 145367878
        Home Phone []: 363547889
student@CsnKhai:~$ finger student
Login: student                          Name: Student KhAI
Directory: /home/student                Shell: /bin/bash
Office: 15, 145367878                   Home Phone: 363547889
On since Tue Oct  6 10:45 (UTC) on tty1    2 hours 4 minutes idle
     (messages off)
On since Tue Oct  6 10:47 (UTC) on pts/0 from khlebusus.fritz.box
   3 seconds idle
No mail.
No Plan.
```

---

## 5. Освоїти довідкову систему Linux, а також команди man та info.
Отримати довідку за розглянутими раніше командами, визначити та описати два ключі для даних команд. Навести приклади.
### Рiшення
Команда finger
**Ключ -m**
Він вимикає пошук за справжнім ім'ям користувача. З ним finger шукає лише за точним логіном.
![alt text](image.png)

Команда passwd
**Ключ -d(-delete)**
Видаляє пароль користувача, робить його порожнім
![alt text](image-1.png)

---

## 6. Вивчити команди more та less за допомогою довідкової системи. 
За допомогою команд переглянути вміст файлів .bash*.
```
DESCRIPTION
     more is a filter for paging through text one screenful at a time.  This
     version is especially primitive.  Users should realize that less(1) pro‐
     vides more(1) emulation plus extensive enhancements.
```
```
DESCRIPTION
       Less is a program similar to more (1), but it has many  more  features.
       Less  does  not  have to read the entire input file before starting, so
       with large input files it starts up faster than text  editors  like  vi
       (1).  Less uses termcap (or terminfo on some systems), so it can run on
       a variety of terminals.  There is even  limited  support  for  hardcopy
       terminals.   (On  a hardcopy terminal, lines which should be printed at
       the top of the screen are prefixed with a caret.)

       Commands are based on both more and vi.  Commands may be preceded by  a
       decimal number, called N in the descriptions below.  The number is used
       by some commands, as indicated.
```
![bash_history](image-2.png)
![bash_logout](image-3.png)
![bashrc](image-4.png)

---

## 7. Описати в планах те, що ви працюєте над лабораторною роботою №1.
Підказка: Необхідно ознайомитись із документацією до команди finger.

За допомогою команди nano .plan додаємо план на лабораторну роботу.

![alt text](image-5.png)

```
student@CsnKhai:~$ finger student
Login: student                          Name: Student KhAI
Directory: /home/student                Shell: /bin/bash
Office: 15, 145367878                   Home Phone: 363547889
On since Tue Oct  6 11:05 (UTC) on tty1    2 hours 24 minutes idle
     (messages off)
On since Tue Oct  6 11:07 (UTC) on pts/0 from khlebusus.fritz.box
   3 seconds idle
No mail.
Plan:
I am working on laboratory work 1
```

---

## 8. Вивести вміст домашнього каталогу за допомогою команди ls, визначити його файли та каталоги. 
Підказка: за допомогою довідкової системи ознайомтеся з командою ls.
```
student@CsnKhai:~$ ls -al
total 40
drwxr-xr-x 3 student student 4096 Dec 17 11:40 .
drwxr-xr-x 3 root    root    4096 Sep 15  2015 ..
-rw------- 1 student student  103 Sep 15  2015 .bash_history
-rw-r--r-- 1 student student  220 Sep 15  2015 .bash_logout
-rw-r--r-- 1 student student 3637 Sep 15  2015 .bashrc
drwx------ 2 student student 4096 Sep 15  2015 .cache
-rw------- 1 student student   71 Oct  6 13:19 .lesshst
-rw-rw-r-- 1 student student   34 Dec 17 11:53 .plan
-rw-r--r-- 1 student student  675 Sep 15  2015 .profile
-rw------- 1 student student   53 Dec 17 11:40 .Xauthority
```
## Висновки
У ході виконання лабораторної роботи №1 я ознайомилася з основами роботи в Linux через командний рядок. Ознайомилася з базовими командами для управління обліковим записом, довідковою системою та командами навігації у файловій системі.
