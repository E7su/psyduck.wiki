```
         _,met$$$$$gg.           e7su@NAVUHODONOSOR
      ,g$$$$$$$$$$$$$$$P.        OS: Debian 9.3 stretch
    ,g$$P""       """Y$$.".      Kernel: x86_64 Linux 4.9.0-4-amd64
   ,$$P'              `$$$.      Uptime: 15m
  ',$$P       ,ggs.     `$$b:    Packages: 2199
  `d$$'     ,$P"'   .    $$$     Shell: bash 4.4.12
   $$P      d$'     ,    $$P     Resolution: 1920x1080
   $$:      $$.   -    ,d$$'     DE: XFCE
   $$\;      Y$b._   _,d$P'      WM: Xfwm4
   Y$$.    `.`"Y$$$$P"'          WM Theme: Default
   `$$b      "-.__               GTK Theme: Xfce [GTK2]
    `Y$$                         Icon Theme: Tango
     `Y$$.                       Font: Sans 10
       `$$b.                     CPU: Intel Core i5-2500K CPU @ 3.7GHz
         `Y$$b.                  GPU: GeForce GTX 560 Ti/PCIe/SSE2
            `"Y$b._              RAM: 1417MiB / 16034MiB
                `""""          
```
# Как выжить после установки Debian?
## Добавить своего пользователя в sudoers, иначе придётся жить без sudo
```
# User privilege specification
root	ALL=(ALL:ALL) ALL
e7su    ALL=(ALL:ALL) ALL
```
## Закомментировать установку с CD-диска (добавить #)
```
vim /etc/apt/sources.list
```
```
# deb cdrom:[Debian GNU/Linux 9.3.0 _Stretch_ - Official amd64 DVD Binary-1 20171209-12:11]/ stretch contrib main
```

## Установить vim
```
sudo apt-get install vim
```

## Поставить дровишки на NVidia (Debian 9)
[NVidia on Debian](https://wiki.debian.org/ru/NvidiaGraphicsDrivers#configure)
Для видеокарт GeForce 4xx и выше (поддерживаемые устройства). Для старых устройств, см. Version 340.105 (legacy GPUs) и Version 304.135 (legacy GPUs).

    Добавьте компоненты "contrib" и "non-free" в файл /etc/apt/sources.list, пример:
```
    # Debian 9 "Stretch"
    deb http://httpredir.debian.org/debian/ stretch main contrib non-free
```
    Обновите списки доступных пакетов. Установите соответствующий пакет linux-headers и пакет модуля ядра:
```
    # apt update
    # apt install linux-headers-$(uname -r|sed 's/[^-]*-[^-]*-//') nvidia-driver
```
    Это установит пакет nvidia-driver. DKMS собирёт модуль nvidia для вашей системы, используя пакет nvidia-kernel-dkms.
    Перезагрузите вашу систему (модуль nouveau должен автоматически добавиться в blacklist, иначе сделайте это вручную).

    (Если нужно обеспечить более высокого разрешения, то смотри [тут](https://askubuntu.com/questions/484258/resolution-640x480-after-installing-nvidia-display-and-cuda-drivers-for-gtx-750/595884#595884).) 

## Включить звук на наушники (или вообще включить):
```
pavucontrol
```

## На всякий
Посмотреть к какой группе относится пользак
```
# getent group sudo 
```
```
sudo:x:27:xyz,abc 
```

# XFCE
```
sudo apt-get install dirmngr
```
```
sudo add-apt-repository ppa:dockbar-main/ppa
sudo apt-get update
sudo apt-get install dockbarx
```
```
sudo apt-get install arc-theme
```
