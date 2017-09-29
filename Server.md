# Server
```
                         ___.                 __                                                  
                     __ _\_ |__  __ __  _____/  |_ __ __    ______ ______________  __ ___________ 
                    |  |  \ __ \|  |  \/    \   __\  |  \  /  ___// __ \_  __ \  \/ // __ \_  __ \
                    |  |  / \_\ \  |  /   |  \  | |  |  /  \___ \\  ___/|  | \/\   /\  ___/|  | \/
                    |____/|___  /____/|___|  /__| |____/  /____  >\___  >__|    \_/  \___  >__|   
                              \/           \/                  \/     \/                 \/       


                                                             y#▓▓▓▓▓▄     
                                                            #▓▓▓▓▓▓▓▓▓    
                                              ¿╓╔###║###M╔  ▓▓▓▓▓▓▓▓▓▓    
                                            ╙║║║║║║║║║║║║║░ └▓▓▓▓▓▓▓▓┘    
                                       ╔╠░    ║║║║║║║║║║║║║N, └╙╩╩╙└      
                                     ╔╠╠╠╠╠,   ╚║║║║║║║║║║║║║║M╔╓╓╓#N,    
                                   ╓╠╠╠╠╠╠╠╠∩   ╙╙      └╙╙║║║║║║║║║║║N   
                                  #╠╠╠╠╠╠╠╠╠╚                ╙║║║║║║║║║║  
                                 ╔╠╠╠╠╠╠╠╠╚                    ╙║║║║║║║║║ 
                          .╓╔╔╓,  ╙╠╠╠╠╠╠╚                      ╙║║║║║║║║Γ
                        .║║║║║║║║,  ╠╠╠╠╠                        ║║║║║║║║║
                        ║║║║║║║║║║  ╠╠╠╠░                                 
                        ╚║║║║║║║║╠  ╠╠╠╠░                        ╓»»»»»»»»
                         ╙╚║║║║╚╙  #╠╠╠╠╠∩                       ▓▓▓▓▓▓▓▓▒
                                 ╔╠╠╠╠╠╠╠╠,                    \▓▓▓▓▓▓▓▓▓ 
                                 `╠╠╠╠╠╠╠╠╠∩                  #▓▓▓▓▓▓▓▓▓Ñ 
                                   ╠╠╠╠╠╠╠╠╠╠              ╓@▓▓▓▓▓▓▓▓▓▓╜  
                                    ╙╠╠╠╠╠╠╚   ┌▓▓₧MmmM₧▓▓▓▓▓▓▓▓▓▓▓▓▓▓    
                                      ╙╠╠╠∩   ╓▓▓▓▓▓▓▓▓▓▓▓▓▓▀░      └     
                                        `    #▓▓▓▓▓▓▓▓▓▓▓▓▓  ╓∩╠╠╠╠∩╔     
                                            "▀▓▓▓▓▓▓▓▓▓▓▓▓  #╠╠╠╠╠╠╠╠░    
                                                  └└└└└└    ╠╠╠╠╠╠╠╠╠╠    
                                                             ╚╠╠╠╠╠╠╠     
                                                               └╙╙╙  
```
## Сopy directory from the server to the local computer
```
scp -r root@localhost:/home/user/tmp/dir .
```

```
dpkg-query -L
```

## Delete binding host-key
```
rm ~/.ssh/known_hosts
```

## Unpack tgz
```
tar -zxvf archive.tgz
```

## Print env variables
```
printenv <имя_переменной>
```

## Check if a command succeeded
```bash
some_command
if [ $? -eq 0 ]; then
    echo OK
else
    echo FAIL
fi
```




# GNU Screen
## Свернуть запущенный скрин
Перевод в командный режим
```CTRL``` + ```A```
Сворачивание текущего скрина
```D```

## Вернуться к свёрнутому скрину
```
screen -r
```

## Бегать по истории
```CTRL``` + ```A``` 
```<esc>```
http://help.ubuntu.ru/wiki/screen

# Crontab
## Отправка писем на почту об успешности выполнения скрипта
http://help.ubuntu.ru/wiki/mta

#TR
```
tr -d "\n"
```


## Users
[Add user](http://yapro.ru/web-master/unix/useradd.html)

## Groups of the user
```
groups <username>
```

## Deb
```
sudo apt-get install devscripts autoconf automake libtool autotools-dev dpkg-dev fakeroot


```
```
sudo dpkg -i zip_3.0-4_i386.deb
```

## restart ClickHouse
```
/etc/init.d/clickhouse-server restart
```

## create symlink
```
ln -s /opt/directory /home/symlink-to-opt-dir
chown -h user:group /home/symlink-to-opt-dir
```

# Tmux
```
Очень хороший способ запустить tmux:
tmux attach || tmux new — делая так, вы сперва пытаетесь подключиться к уже существующему серверу tmux, если он существует; если такого ещё нет — создаёте новый.

После этого вы попадаете в полноценную консоль.
Ctrl+b d — отключиться. (Точно так же вы отключитесь, если прервётся соединение. Как подключиться обратно и продолжить работу — см. выше.)

В одной сессии может быть сколько угодно окошек:
Ctrl+b c — создать окошко;
Ctrl+b 0...9 — перейти в такое-то окошко;
Ctrl+b p — перейти в предыдущее окошко;
Ctrl+b n — перейти в следующее окошко;
Ctrl+b l — перейти в предыдущее активное окошко (из которого вы переключились в текущее);
Ctrl+b & — закрыть окошко (а можно просто набрать exit в терминале).

В одном окошке может быть много панелей:
Ctrl+b % — разделить текущую панель на две, по вертикали;
Ctrl+b " — разделить текущую панель на две, по горизонтали (это кавычка, которая около Enter, а не Shift+2);
Ctrl+b →←↑↓ — переходить между панелями;
Ctrl+b x — закрыть панель (а можно просто набрать exit в терминале).

Недостаток — непривычным становится скроллинг:
Ctrl+b PgUp — вход в «режим копирования», после чего:
PgUp, PgDown — скроллинг;
q — выход из «режима копирования».
```

## Check md5
```
md5sum filename
```

## Build deb-packages
[https://habrahabr.ru/post/78094/](Build deb-packages)
[Dirs](https://www.debian.org/doc/manuals/maint-guide/dother.ru.html)

## Find
```
find ./ -name 'conf'
```

## Откуда у пакета растут руки
```
apt-cache policy spark
```

## Просмотр пакетов из deb-репы
```
apt-cache policy python-numpy
apt-cache policy python-scipy
```

## Откат пакета если он из репы
```
apt install ololo-spark2=0.1-5
```

## Find str in files
```
grep -I "str"
```

## Chage editor for crontab
```
EDITOR=vim crontab -e
```

[Debian](http://qref.sourceforge.net/Debian/quick-reference/ch-package.ru.html)
[tar](https://inside-it.ru/10-komand-tar-s-primerami-dlya-sozdaniya-raspakovki-arhivov-v-linux/)


```
Специальные параметры, те параметры которые уже установлены и доступны для пользователя. Эти параметры невозможно назначить внутри скрипта. Список таких параметров:

$1 — $9 — Это так называемые позиционные параметры, служат для передачи аргументов командной строки.
Если аргументов больше 9, то они должны заключаться в фигурные скобки{}
$0 — Имя скрипта который был запущен.
$# — Количество аргументов командной строки или позиционных параметров
$? — Код с которым была завершена предыдущая команда. Если команда была выполнена удачно,
то значение этой переменной будет 0, если же неудачно то не 0.
$$ — Номер процесса под которым исполняется данный скрипт, очень удобно использовать
в имени файла что бы сделать его уникальным.
$! — Номер последнего, запущенного в фоне процесса.
$- Список флагов переданных сценарию. Годиться разве что для проверки интерактивного режима.
$* — Данный параметр содержит в себе все параметры переданные из командной строки.
$@ — То же самое что $*, только каждый параметр представлен отдельно.
$_	— Специальная переменная, содержит последний аргумент предыдущей команды.
```

[Управление общими библиотеками](https://www.ibm.com/developerworks/ru/library/l-lpic1-v3-102-3/index.html)



## OpenBLAS
### Install
```
apt-get install libopenblas-base
```
## Update alternatives
```
update-alternatives --config liblapack.so.3
update-alternatives --config libblas.so.3
```
```
ldconfig -v -p | grep 'blas\|lapack'
```
```
docker@8e709b2f0263:/$ ldconfig -v -p | grep 'blas\|lapack'
	libopenblas.so.0 (libc6,x86-64) => /usr/lib/libopenblas.so.0
	liblapack.so.3 (libc6,x86-64) => /usr/lib/liblapack.so.3
	libblas.so.3 (libc6,x86-64) => /usr/lib/libblas.so.3

```
### ~/.bashrc
```
export LD_LIBRARY_PATH=/usr/lib/liblapack.so:/usr/lib/libblas.so
```
```
source ~/.bashrc 
```

```
dpkg -L libopenblas-base
```

```
/usr/lib/spark2/bin/spark-shell 

import com.github.fommil.netlib.BLAS
println(BLAS.getInstance().getClass().getName())
```