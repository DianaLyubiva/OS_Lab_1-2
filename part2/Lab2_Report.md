# OS_Lab_2_Report

### 1) Вивчити команду tree. Освоїти техніку застосування шаблону, наприклад, вивести всі файли, які містять символ с, або файли, які містять певну послідовність символів. Вивести підкаталоги кореневого каталогу до другого рівня вкладеності включно.

Для виводу підкаталогів кореневого каталогу до другого рівня вкладеності я перейшла в кореневий каталог командою `cd /` і виконала `tree` з ключем `-L 2`, який обмежує глибину виводу. Вивід скорочено.

```
student@CsnKhai:~$ cd /
student@CsnKhai:/$ tree -L 2
.
├── bin
│   ├── bash
│   ├── bunzip2
│   ├── busybox
│   ├── bzcat
│   ├── bzcmp -> bzdiff
│   ├── bzdiff
│   ├── bzegrep -> bzgrep
│   ├── bzexe
│   ├── bzfgrep -> bzgrep
│   ├── bzgrep
...
├── tmp
├── usr
│   ├── bin
│   ├── games
│   ├── include
│   ├── lib
│   ├── local
│   ├── sbin
│   ├── share
│   └── src
├── var
│   ├── backups
│   ├── cache
│   ├── lib
│   ├── local
│   ├── lock -> /run/lock
│   ├── log
│   ├── mail
│   ├── opt
│   ├── run -> /run
│   ├── spool
│   └── tmp
└── vmlinuz -> boot/vmlinuz-3.13.0-63-generic

260 directories, 658 files
```

Далі я створила в домашньому каталозі каталог `data` з підкаталогами `boys` і `girls`, а в каталозі `boys` створила три файли командою `touch`.

```
student@CsnKhai:~$ mkdir -p data/boys data/girls
student@CsnKhai:~$ tree
.
└── data
    ├── boys
    └── girls

3 directories, 0 files
student@CsnKhai:~$ cd data/boys
student@CsnKhai:~/data/boys$ touch boy1 boy2 boy3
student@CsnKhai:~/data/boys$ ls -la
total 8
drwxrwxr-x 2 student student 4096 Dec 17 13:21 .
drwxrwxr-x 4 student student 4096 Dec 17 13:16 ..
-rw-rw-r-- 1 student student    0 Dec 17 13:21 boy1
-rw-rw-r-- 1 student student    0 Dec 17 13:21 boy2
-rw-rw-r-- 1 student student    0 Dec 17 13:21 boy3
```

Шаблон `'*boy*'` знаходить усі файли, у назві яких є послідовність `boy`.

```
student@CsnKhai:~$ tree -P '*boy*'
.
└── data
    ├── boys
    │   ├── boy1
    │   ├── boy2
    │   └── boy3
    └── girls

3 directories, 3 files
```

### 2) За допомогою якої команди можна визначити тип файлу (наприклад, текстовий чи бінарний)? Навести приклад.

Тип файлу визначається командою `file`. Вона аналізує вміст файлу, а не його розширення. Для прикладу я створила файл `lab2` і записала в нього текст за допомогою редактора `nano`.

```
student@CsnKhai:~$ touch lab2
student@CsnKhai:~$ nano lab2
```
![nano lab2](image.png)

Команда визначила, що `lab2` є текстовим файлом у кодуванні ASCII.

```
student@CsnKhai:~$ file lab2
lab2: ASCII text
```

### 3) Опанувати навички навігації по файловій системі за допомогою відносних та абсолютних шляхів. Як можна повернутися до домашнього каталогу з будь-якого місця у файловій системі?

Відносний шлях вказується від поточного каталогу:

```
student@CsnKhai:~$ cd data/boys
student@CsnKhai:~/data/boys$
```

Абсолютний шлях вказується повністю, починаючи від кореневого каталогу `/`:

```
student@CsnKhai:~$ cd /home/student/data/boys
student@CsnKhai:~/data/boys$
```

Повернутися до домашнього каталогу з будь-якого місця можна командою `cd`:

```
student@CsnKhai:~/data/boys$ cd
student@CsnKhai:~$
```

### 4) Ознайомитись із різними ключами команди ls. Навести приклади роздруківки каталогів за допомогою різних ключів. Пояснити виведену на термінал інформацію за допомогою ключів -l та -a.

`ls -a` виводить усі файли, включно з прихованими (назва яких починається з крапки).

```
student@CsnKhai:~$ ls -a
.   .bash_history  .bashrc  data  .lesshst  .profile
..  .bash_logout   .cache   lab2  .plan     .Xauthority
```

`ls -l` виводить список у розширеному форматі: тип об'єкта, права доступу, кількість жорстких посилань, власника, групу, розмір у байтах, дату останньої зміни та ім'я. Приховані файли не показуються.

```
student@CsnKhai:~$ ls -l
total 8
drwxrwxr-x 4 student student 4096 Dec 17 13:16 data
-rw-rw-r-- 1 student student    6 Dec 17 13:35 lab2
```

`ls -la` поєднує обидва ключі: виводить усі файли, включно з прихованими, у розширеному форматі.

```
student@CsnKhai:~$ ls -la
total 48
drwxr-xr-x 4 student student 4096 Dec 17 13:34 .
drwxr-xr-x 3 root    root    4096 Sep 15  2015 ..
-rw------- 1 student student  103 Sep 15  2015 .bash_history
-rw-r--r-- 1 student student  220 Sep 15  2015 .bash_logout
-rw-r--r-- 1 student student 3637 Sep 15  2015 .bashrc
drwx------ 2 student student 4096 Sep 15  2015 .cache
drwxrwxr-x 4 student student 4096 Dec 17 13:16 data
-rw-rw-r-- 1 student student    6 Dec 17 13:35 lab2
-rw------- 1 student student   71 Oct  6 13:19 .lesshst
-rw-rw-r-- 1 student student   34 Dec 17 11:53 .plan
-rw-r--r-- 1 student student  675 Sep 15  2015 .profile
-rw------- 1 student student   53 Dec 17 11:40 .Xauthority
```

### 5) Виконати таку послідовність операцій:
- створити в домашньому каталозі підкаталог;
- у цьому підкаталозі створити файл, що містить інформацію про каталоги, що знаходяться в кореневому каталозі (використовуючи операції перенаправлення введення-виведення);
- переглянути створений файл;
- скопіювати створений файл у домашній каталог, використовуючи відносну та абсолютну адресацію;
- видалити створений раніше підкаталог із файлом із запитом на видалення;
- видалити файл, скопійований до домашнього каталогу.

У підкаталозі `data` я створила файл `dirstr`, перенаправивши в нього вивід команди `ls -la` за допомогою оператора `>`. Вміст файлу переглянула командою `less`.

```
student@CsnKhai:~$ cd data
student@CsnKhai:~/data$ ls -la ../ > dirstr
student@CsnKhai:~/data$ less dirstr
```
```
total 80
drwxr-xr-x 21 root root  4096 Sep 15  2015 .
drwxr-xr-x 21 root root  4096 Sep 15  2015 ..
drwxr-xr-x  2 root root  4096 Sep 15  2015 bin
drwxr-xr-x  3 root root  4096 Sep 15  2015 boot
drwxr-xr-x 14 root root  4000 Dec 17 11:25 dev
drwxr-xr-x 83 root root  4096 Dec 17 11:25 etc
drwxr-xr-x  3 root root  4096 Sep 15  2015 home
lrwxrwxrwx  1 root root    33 Sep 15  2015 initrd.img -> boot/initrd.img-3.13.0-63-generic
drwxr-xr-x 22 root root  4096 Sep 15  2015 lib
drwx------  2 root root 16384 Sep 15  2015 lost+found
drwxr-xr-x  2 root root  4096 Sep 15  2015 media
drwxr-xr-x  2 root root  4096 Apr 10  2014 mnt
drwxr-xr-x  2 root root  4096 Sep 15  2015 opt
dr-xr-xr-x 81 root root     0 Dec 17 11:25 proc
drwx------  5 root root  4096 Sep 15  2015 root
drwxr-xr-x 16 root root   540 Dec 17 11:39 run
drwxr-xr-x  2 root root  4096 Sep 15  2015 sbin
drwxr-xr-x  2 root root  4096 Sep 15  2015 srv
dr-xr-xr-x 13 root root     0 Dec 17 11:25 sys
drwxrwxrwt  2 root root  4096 Dec 17 15:17 tmp
drwxr-xr-x 10 root root  4096 Sep 15  2015 usr
drwxr-xr-x 11 root root  4096 Sep 15  2015 var
lrwxrwxrwx  1 root root    30 Sep 15  2015 vmlinuz -> boot/vmlinuz-3.13.0-63-generic
```

Потім скопіювала файл у домашній каталог командою `cp` за відносною адресою `../` (на рівень вище).

```
student@CsnKhai:~/data$ cp dirstr ../
student@CsnKhai:~/data$ cd
student@CsnKhai:~$ ls -la
total 52
drwxr-xr-x 4 student student 4096 Dec 17 14:06 .
drwxr-xr-x 3 root    root    4096 Sep 15  2015 ..
-rw------- 1 student student  103 Sep 15  2015 .bash_history
-rw-r--r-- 1 student student  220 Sep 15  2015 .bash_logout
-rw-r--r-- 1 student student 3637 Sep 15  2015 .bashrc
drwx------ 2 student student 4096 Sep 15  2015 .cache
drwxrwxr-x 4 student student 4096 Dec 17 14:03 data
-rw-rw-r-- 1 student student  666 Dec 17 14:06 dirstr
-rw-rw-r-- 1 student student    6 Dec 17 13:35 lab2
-rw------- 1 student student   71 Dec 17 14:06 .lesshst
-rw-rw-r-- 1 student student   34 Dec 17 11:53 .plan
-rw-r--r-- 1 student student  675 Sep 15  2015 .profile
-rw------- 1 student student   53 Dec 17 11:40 .Xauthority
```

Після цього я видалила файл із домашнього каталогу та з підкаталогу `data` командою `rm`.

```
student@CsnKhai:~$ rm dirstr
student@CsnKhai:~$ ls
data  lab2
student@CsnKhai:~$ cd data
student@CsnKhai:~/data$ ls
boys  dirstr  girls
student@CsnKhai:~/data$ rm dirstr
student@CsnKhai:~/data$ ls
boys  girls
```

### 6) Виконати таку послідовність операцій:
- створити в домашньому каталозі підкаталог test;
- скопіювати в цей каталог файл .bash_history, змінивши його ім'я на labwork2;
- створити жорстке та м'яке посилання на файл labwork2 у підкаталозі test;
- як визначити м'яке та жорстке посилання, що означають ці поняття;
- змініть дані, відкривши символічне посилання. Які зміни відбудуться і чому?
- перейменуйте файл жорсткого посилання на файл hard_lnk_labwork2;
- перейменуйте файл м'якого посилання на файл symb_lnk_labwork2;
- потім видаліть файл labwork2. Які відбулися зміни та чому?

Я створила підкаталог `test` командою `mkdir` і скопіювала в нього файл `.bash_history` під новим іменем `labwork2`.

```
student@CsnKhai:~$ mkdir test
student@CsnKhai:~$ ls
data  lab2  test
student@CsnKhai:~$ cp .bash_history ./test/labwork2
student@CsnKhai:~$ cd test
student@CsnKhai:~/test$ ls
labwork2
```

**Жорстке посилання** — це додаткове ім'я для того самого файлу на диску. Воно має той самий номер inode, що й оригінал, тому вміст залишається доступним, доки існує хоча б одне ім'я. Створюється командою `ln`.

**М'яке (символьне) посилання** — це окремий файл-ярлик, який зберігає лише шлях до оригінального файлу. Воно має власний inode і тип `l`. Якщо оригінал видалити, посилання стає недійсним. Створюється командою `ln -s`.

```
student@CsnKhai:~/test$ ln labwork2 hllb2
student@CsnKhai:~/test$ ln -s labwork2 slllb2
student@CsnKhai:~/test$ ls -lai
total 16
61037 drwxrwxr-x 2 student student 4096 Dec 17 14:26 .
  476 drwxr-xr-x 5 student student 4096 Dec 17 14:21 ..
61039 -rw------- 2 student student  103 Dec 17 14:22 hllb2
61039 -rw------- 2 student student  103 Dec 17 14:22 labwork2
61040 lrwxrwxrwx 1 student student    8 Dec 17 14:26 slllb2 -> labwork2
```

За допомогою команди `mv` я перейменувала посилання.

```
student@CsnKhai:~/test$ mv hllb2 hard_lnk_labwork2
student@CsnKhai:~/test$ mv slllb2 symb_lnk_labwork2
student@CsnKhai:~/test$ ls
hard_lnk_labwork2  labwork2  symb_lnk_labwork2
```

Після видалення файлу `labwork2` жорстке посилання продовжує працювати, бо дані на диску не видаляються, доки на них посилається хоча б одне ім'я. М'яке посилання перестало працювати, бо файлу за шляхом `labwork2` більше не існує.

```
student@CsnKhai:~/test$ rm labwork2
student@CsnKhai:~/test$ ls -la
total 12
drwxrwxr-x 2 student student 4096 Dec 17 14:28 .
drwxr-xr-x 5 student student 4096 Dec 17 14:21 ..
-rw------- 1 student student  103 Dec 17 14:22 hard_lnk_labwork2
lrwxrwxrwx 1 student student    8 Dec 17 14:26 symb_lnk_labwork2 -> labwork2
student@CsnKhai:~/test$ cat symb_lnk_labwork2
cat: symb_lnk_labwork2: No such file or directory
student@CsnKhai:~/test$ cat hard_lnk_labwork2
sudo su
top
sudo update.rc ssh defaults
sudo update-rc.d ssh defaults
sudo reboot
sudo shutdown -h now
```

### 7) Використовуючи утиліту locate знайти всі файли, в яких зустрічається послідовність squid і traceroute.

Утиліта `locate` шукає файли за назвою в заздалегідь створеній базі даних, тому працює дуже швидко. Файлів із послідовністю `squid` у системі не знайдено, бо проксі-сервер squid не встановлений. Для `traceroute` знайдено кілька файлів: виконувані файли, man-сторінки, модуль ядра тощо.

```
student@CsnKhai:/$ locate squid
student@CsnKhai:/$ locate traceroute
/etc/alternatives/traceroute6
/etc/alternatives/traceroute6.8.gz
/lib/modules/3.13.0-63-generic/kernel/drivers/tty/n_tracerouter.ko
/usr/bin/traceroute6
/usr/bin/traceroute6.iputils
/usr/share/man/man8/traceroute6.8.gz
/usr/share/man/man8/traceroute6.iputils.8.gz
/var/lib/dpkg/alternatives/traceroute6
```

Через те, що пошук `squid` нічого не знайшов я виконала пошук за послідовністю `passwd` (вивід скорочено):

```
student@CsnKhai:/$ locate passwd
/etc/passwd
/etc/passwd-
/etc/cron.daily/passwd
/etc/init/passwd.conf
/etc/pam.d/chpasswd
/etc/pam.d/passwd
/etc/security/opasswd
/usr/bin/gpasswd
/usr/bin/passwd
/usr/sbin/chgpasswd
/usr/sbin/chpasswd
/usr/sbin/update-passwd
...
```

### 8) Визначити, які розділи змонтовані у системі, і навіть типи цих розділів.

Команда `mount` без параметрів виводить список змонтованих файлових систем у форматі: пристрій, точка монтування, тип файлової системи та параметри доступу.

```
student@CsnKhai:/$ mount
/dev/sda1 on / type ext4 (rw,errors=remount-ro)
proc on /proc type proc (rw,noexec,nosuid,nodev)
sysfs on /sys type sysfs (rw,noexec,nosuid,nodev)
none on /sys/fs/cgroup type tmpfs (rw)
none on /sys/fs/fuse/connections type fusectl (rw)
none on /sys/kernel/debug type debugfs (rw)
none on /sys/kernel/security type securityfs (rw)
udev on /dev type devtmpfs (rw,mode=0755)
devpts on /dev/pts type devpts (rw,noexec,nosuid,gid=5,mode=0620)
tmpfs on /run type tmpfs (rw,noexec,nosuid,size=10%,mode=0755)
none on /run/lock type tmpfs (rw,noexec,nosuid,nodev,size=5242880)
none on /run/shm type tmpfs (rw,nosuid,nodev)
none on /run/user type tmpfs (rw,noexec,nosuid,nodev,size=104857600,mode=0755)
none on /sys/fs/pstore type pstore (rw)
systemd on /sys/fs/cgroup/systemd type cgroup (rw,noexec,nosuid,nodev,none,name=systemd)
```

Основні типи розділів:
- `ext4` — основний дисковий розділ `/dev/sda1`, змонтований як кореневий каталог `/`;
- `proc` — віртуальна файлова система з інформацією про процеси та ядро;
- `sysfs` — віртуальна файлова система для інформації про пристрої та драйвери;
- `devtmpfs` — файлова система з файлами пристроїв у каталозі `/dev`;
- `devpts` — файлова система псевдотерміналів (pts);
- `tmpfs` — тимчасова файлова система в оперативній пам'яті;
- `cgroup`, `debugfs`, `securityfs`, `pstore`, `fusectl` — службові віртуальні файлові системи ядра.

### 9) Підрахувати кількість рядків, що містять задану послідовність символів у заданому файлі.

Команда `grep` з ключем `-c` виводить не самі рядки, а кількість рядків, у яких зустрічається задана послідовність. У файлі `/etc/passwd` послідовність `bin` міститься в 22 рядках.

```
student@CsnKhai:/$ grep -c "bin" /etc/passwd
22
```

### 10) Використовуючи команду find знайти всі файли в каталозі /etc, що містять послідовність символів host.

Команда `find` шукає файли в каталозі `/etc` і всіх його підкаталогах. Ключ `-name "*host*"` задає шаблон назви. Повідомлення `Permission denied` означає, що користувач `student` не має прав на читання каталогу `/etc/ssl/private`.

```
student@CsnKhai:/$ find /etc -name "*host*"
find: `/etc/ssl/private': Permission denied
/etc/hosts
/etc/hosts.allow
/etc/ssh/ssh_host_ed25519_key.pub
/etc/ssh/ssh_host_ecdsa_key.pub
/etc/ssh/ssh_host_rsa_key
/etc/ssh/ssh_host_rsa_key.pub
/etc/ssh/ssh_host_ecdsa_key
/etc/ssh/ssh_host_dsa_key.pub
/etc/ssh/ssh_host_dsa_key
/etc/ssh/ssh_host_ed25519_key
/etc/init/hostname.conf
/etc/hostname
/etc/hosts.deny
/etc/host.conf
/etc/dbus-1/system.d/org.freedesktop.hostname1.conf
```

### 11) Вивести всі об'єкти каталогу /etc, що містять послідовність символів ss. Як можна продублювати аналогічну команду, використовуючи зв'язку з командою grep?

Для виводу об'єктів я використала шаблон `/etc/*ss*`, де символ `*` означає будь-яку кількість будь-яких символів. Шаблон розгортається оболонкою bash ще до запуску команди. Ключ `-d` виводить каталоги (наприклад, `ssh` і `ssl`) як назви, а не їхній вміст.

```
student@CsnKhai:~$ ls -d /etc/*ss*
/etc/insserv         /etc/issue          /etc/passwd   /etc/ssl
/etc/insserv.conf    /etc/issue.net      /etc/passwd-  /etc/upstart-xsessions
/etc/insserv.conf.d  /etc/nsswitch.conf  /etc/ssh
```

Цю команду можна продублювати за допомогою конвеєра `|` і команди `grep`. Команда `ls /etc` виводить усі об'єкти каталогу, а `grep ss` залишає лише ті рядки, у яких зустрічається послідовність `ss`. Результат збігається з попереднім.

```
student@CsnKhai:~$ ls /etc | grep ss
insserv
insserv.conf
insserv.conf.d
issue
issue.net
nsswitch.conf
passwd
passwd-
ssh
ssl
upstart-xsessions
```

Також можна виконати рекурсивний пошук у всіх підкаталогах `/etc` за допомогою `locate` і `grep`. У цьому випадку `grep` перевіряє весь шлях, тому у вивід потрапляють і файли всередині каталогів `ssh` та `ssl` (вивід скорочено).

```
student@CsnKhai:/$ locate /etc/ | grep "ss"
/etc/insserv
/etc/insserv.conf
/etc/insserv.conf.d
/etc/issue
/etc/issue.net
/etc/nsswitch.conf
/etc/passwd
/etc/passwd-
/etc/ssh
/etc/ssl
...
/etc/systemd/system/sshd.service
/etc/ufw/applications.d/openssh-server
```

### 12) Організувати поекранну роздруківку вмісту каталогу /etc.

Вивід команди `ls -la /etc` передається через конвеєр `|` у програму `less`, яка показує його посторінково.

```
student@CsnKhai:/$ ls -la /etc | less
total 740
drwxr-xr-x 83 root root    4096 Dec 17 11:25 .
drwxr-xr-x 21 root root    4096 Sep 15  2015 ..
-rw-r--r--  1 root root    2981 Sep 15  2015 adduser.conf
drwxr-xr-x  2 root root    4096 Sep 15  2015 alternatives
drwxr-xr-x  3 root root    4096 Sep 15  2015 apm
drwxr-xr-x  3 root root    4096 Sep 15  2015 apparmor
drwxr-xr-x  8 root root    4096 Sep 15  2015 apparmor.d
drwxr-xr-x  6 root root    4096 Sep 15  2015 apt
-rw-r--r--  1 root root    2177 Apr  9  2014 bash.bashrc
...
```

### 13) Які бувають типи пристроїв і як визначити тип пристрою? Навести приклади.

Пристрої в Linux представлені файлами в каталозі `/dev`. Тип пристрою визначається першим символом у виводі `ls -l` або командою `file`:
- `c` (character) — символьний пристрій, дані передаються посимвольно потоком;
- `b` (block) — блоковий пристрій, дані зчитуються і записуються блоками (жорсткі диски, розділи, CD-ROM).

Замість розміру файлу для пристроїв виводяться два числа: старший (major) номер, що визначає драйвер, і молодший (minor) номер конкретного пристрою.

```
student@CsnKhai:~$ cd /dev
student@CsnKhai:/dev$ ls -l
total 0
...
crw-rw-rw-  1 root    root      1,   3 Dec 17 11:25 null
brw-rw----  1 root    disk      8,   0 Dec 17 11:25 sda
brw-rw----  1 root    disk      8,   1 Dec 17 11:25 sda1
brw-rw----+ 1 root    cdrom    11,   0 Dec 17 11:25 sr0
crw-rw-rw-  1 root    tty       5,   0 Dec 17 12:49 tty
crw-------  1 student tty       4,   1 Dec 17 11:28 tty1
...
```

```
student@CsnKhai:/dev$ file sda1
sda1: block special
student@CsnKhai:/dev$ file tty
tty: character special
```

### 14) Як визначити тип файлу у системі, які типи файлів бувають?

Тип файлу визначається першим символом у виводі `ls -l` або командою `file`. У Linux є такі типи файлів:

Звичайний файл (`-`) — текстові документи, програми, дані.

```
student@CsnKhai:/$ file /etc/passwd
/etc/passwd: ASCII text
```

Каталог (`d`) — спеціальний файл, що містить список інших файлів і каталогів.

```
student@CsnKhai:/$ file /etc
/etc: directory
```

Символьне посилання (`l`) — вказівник на інший файл.

```
student@CsnKhai:/$ file /dev/cdrom
/dev/cdrom: symbolic link to `sr0'
```

Символьний пристрій (`c`) — пристрій з потоковою передачею даних, наприклад термінал.

```
student@CsnKhai:/$ file /dev/tty
/dev/tty: character special
```

Блоковий пристрій (`b`) — пристрій з блоковим доступом, наприклад розділ диска.

```
student@CsnKhai:/$ file /dev/sda1
/dev/sda1: block special
```

Сокет (`s`) — використовується для обміну даними між процесами.

```
student@CsnKhai:/$ file /dev/log
/dev/log: socket
```

Іменований канал (`p`) — також використовується для міжпроцесної взаємодії: дані, записані в канал одним процесом, читає інший процес.

### 15) Вивести перші 5 файлів каталогу, яких нещодавно здійснено доступом у каталозі /etc.

Ключ `-u` команди `ls` використовує час останнього доступу замість часу зміни, а ключ `-t` сортує список за цим часом (спочатку найновіші). Вивід передається в команду `head -n 6`: перший рядок займає підсумок `total`, а наступні 5 рядків є потрібними файлами.

```
student@CsnKhai:/$ ls -ltu /etc | head -n 6
total 732
drwxr-xr-x 2 root root    4096 Dec 17 14:36 opt
drwxr-xr-x 2 root root    4096 Dec 17 14:36 rc6.d
drwxr-xr-x 2 root root    4096 Dec 17 14:36 console-setup
drwxr-xr-x 2 root root    4096 Dec 17 14:36 rc1.d
drwxr-xr-x 2 root root    4096 Dec 17 14:36 rc4.d
```

### Висновки

У ході виконання лабораторної роботи №2 я опанувала навігацію файловою системою Linux за допомогою відносних і абсолютних шляхів, створення, копіювання та видалення файлів і каталогів, а також перенаправлення виводу та конвеєри. Я розібралася з різницею між жорсткими та символьними посиланнями і з типами файлів і пристроїв.
