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

## Deb
```
sudo apt-get install devscripts autoconf automake libtool autotools-dev dpkg-dev fakeroot

```

## restart ClickHouse
```
/etc/init.d/clickhouse-server restart
```

## create simlink
```
ln -s /opt/directory /home/symlink-to-opt-dir
chown -h user:group /home/symlink-to-opt-dir
```