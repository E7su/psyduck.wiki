# Docker
```
                                                    ##        .            
                                              ## ## ##       ==            
                                           ## ## ## ##      ===            
                                       /""""""""""""""""\___/ ===        
                                  ~~~ {~~ ~~~~ ~~~ ~~~~ ~~ ~ /  ===- ~~~   
                                       \______ o          __/            
                                         \    \        __/             
                                          \____\______/                

                                          |          |
                                       __ |  __   __ | _  __   _
                                      /  \| /  \ /   |/  / _\ | 
                                      \__/| \__/ \__ |\_ \__  |
```
## Create group without password on OS X
```
sudo visudo -s
```
```
%docker         ALL=(ALL)          NOPASSWD: ALL
```
```
sudo visudo -c
sudo dscl . append /Groups/wheel GroupMembership whale
```

[Install Docker](https://docs.docker.com/engine/installation/)

## Install Docker on Debian Jessie  
```
apt-get update  
apt-get install docker.io
```

## Install Docker on Bunsenlabs Hydrogen
```
sudo apt-get install      apt-transport-https      ca-certificates      curl      gnupg2      software-properties-common

curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -

sudo apt-key fingerprint 0EBFCD88

sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/debian \
   $(lsb_release -cs) \
   stable"

sudo apt-get update
sudo apt-get install docker-ce
sudo vim /etc/apt/sources.list # change bunsenlabs -> jessie
sudo apt-get update
sudo apt-get install docker-ce
sudo docker run hello-world
```

## Example
```
sudo docker run --rm parseq/hello-docker <message>
```
```
Контейнер может быть запущен в режиме демона (ключ -d) и на переднем плане (foreground). Во втором случае можно присоединить к контейнеру терминал и взаимодействовать с ним в интерактивном режиме:

docker run --rm --name stepik-task -it ubuntu:14.04

Ключ --name задает имя создаваемому контейнеру, а ключ --rm указывает на то, что после завершения работы контейнер будет удален
```

## Стянуть образ
```
docker pull ubuntu:15.04
```

## Посмотреть совокупность слоёв образа
```
docker history ubuntu:15.04
```
```
Слои образа только для чтения, слои контейнера как для чтения, так и для записи
layered-file-system работает по принципу copy-on-write (копирование при записи - копирует файл перед изменением)
хранит в слоях

```

[Images and Layers](https://docs.docker.com/engine/userguide/storagedriver/imagesandcontainers/#images-and-layers)

## view the approximate size of a running container
```
docker ps -s
```

## Info about implementation storage driver
```
docker info
```

## Удалить все контейнеры кроме тех, который оканчиваются на '_data':
```
docker rm $(docker ps -a | grep -v "_data" | awk 'NR>1 {print $1}')
```

## Монтирование директорий
```
Для хранения персистентных данных могут использоваться директории хоста. Для того, чтобы примонтировать директорию необходимо добавить ключ -v, например:

docker run --rm -it -v /home:/home ubuntu:14.04

Первый аргумент – откуда происходит монтирование, второй – куда. В приведенном примере директория /home доступна из контейнера.

Помните, что возможность монтировать любые директории хоста дает пользователю, запускающему Docker-контейнеры, неограниченные полномочия на хосте!
```
```
Docker контейнер - один или несколько линукс процессов, заущенных в изолированном окружении
```
## Union filesystem


## Примонтировать файл вместо директории (вместо дев-нула)
```
sudo docker run --rm -it -v /home/stepik/message:/dev/null parseq/stepik-mount-files
```

## Hack
```bash
sudo su
adduser regular
usermod -a -G docker regular
su regular
sudo su
# regular is not in the sudoer file. This incident will be reported.

# And now... magic!
docker run --rm -it -v /etc/sudoers.d:/etc/sudoers.d ubuntu:16.04
echo "regular ALL=(ALL) ALL" > helloroot
chmod 0440 helloroot
mv helloroot /etc/sudoers.d/
exit
sudo su
# YEAH!
```

## Data volumes
Для хранения данных можно использовать [data volumes](https://docs.docker.com/engine/admin/volumes/volumes/), фактически, файлы в этом случае также хранятся в директориях хоста, но Docker определяет путь хранения самостоятельно. Как и в случае с монтированием директорий хоста, файлы и директории в data volumes сохраняются, даже если контейнер, который их использует, был удален.
```bash
docker run -v /srv -t --rm ubuntu:16.04
echo 'Hello World!' > /srv/message
cat /srv/message
docker run -v /srv -t --rm ubuntu:16.04
cat /srv/message
# No such file or directory
# Для каждого контейнера создаются собственные data volumes
# Поэтому разные контейнеры не видят файл

# Фиксится созданием data volume container
docker create -v /srv --name store ubuntu:16.04 /bin/true
# - create - отличается от run тем, что после создания контейнера он не стартует
docker ps -a  # список контейнеров
# для доступа к томам этого контейнера
docker run -it --rm --volumes-from store ubuntu:16.04
echo 'Hello World!' > /srv/message
cat /srv/message
exit
docker run -it --rm --volumes-from store ubuntu:16.04
cat /srv/message
# Hello World!
```

Docker[никогда не удаляет](https://docs.docker.com/engine/admin/volumes/volumes/) data volumes, даже если контейнеры, которые их создали, удалены.
Для того чтобы посмотреть список осиротевших томов, используйте команду:
```
docker volume ls -qf dangling=true
```
Для удаления таких томов:
```
docker volume rm $(docker volume ls -qf dangling=true)
```

## Способы ваимодействия с приложениями, запущенными в контейнере:
* с помощью портов (возможен, если запущенное приложение слушает и отвечает на определённом порту)
* с использованием командной строки (мб полезен для отладки приложения, работающего в контейнере)
* общение двух и более контейнеров

Если в контейнере запущены приложения, слушающие на определенных портах, можно обеспечить доступ к этим портам с хоста.
Для того чтобы пробросить порты контейнера при запуске необходимо использовать ключ -p:
```
docker run -d --name port-export -p <port_on_host_machine>:<port_inside_container> image
```

Для подключения к уже запущенному контейнеру удобно использовать команду:
```
docker exec -it <container-name> bash
```
В ранних версиях docker exec не устанавливала переменную TERM, что приводило к тому, что после подключения к контейнеру невозможно было использовать ряд программ, использующих терминал, например, htop или nano. Для решения нужно было задать значение переменной TERM при подключении:
```
docker exec -it <container-name> env TERM=xterm bash
```
В версии 1.13 проблема была устранена.

### Показать список сетей
```
docker network ls
```
```
NETWORK ID          NAME                DRIVER              SCOPE
9caebecec50d        bridge              bridge              local
fce8b20b68cb        host                host                local
fc8c32f13841        none                null                local
```
none - отключает взаимодействие между контейнерами (если нужно изолировать контейнер и заблокировать сетевое взаимодействие)
host - сетевое устройство хоста переносится напрямую в контейнер
bridge - (по умолчанию) контейнер получает собственный IP-адрес

## Взаимодействие контейнеров с помощью сетевого взаимодействия
Контейнеры взаимодействуют с собой так, как если бы они находились в одной сети.
```
docker run -it --rm --name one ubuntu:16.04
ifconfig
ip route
ping 8.8.8.8
nc <ip_two>
# > Hello from one!
```
```
docker run -it --rm --name two ubuntu:16.04
ifconfig
nc -l 12345
# < Hello from one!
```
Возможно взаимодействие контейнеров только по IP адресу. Чтобы обращаться по имени нужна кастомная сеть.

Минусы bridge:
- контейнеры могут обращаться друг к другу только по IP адресу
- все контейнеры попадают в одну сеть (нет изолированности, это небезопасно)

## Создание собственной сети
```
docker network create <custom>
```
## Просмотр параметров сети
```
docker network inspect <custom> | more
```
## Подключение контейнера при запуске к сети
```
docker run -it --rm --name one --network=custom ubuntu:16.04
```
В собственной сети можно обращаться по DNS именам

## Создание образов:
* из контейнеров
* с использованием Dockerfile

## Список образов в системе
```
docker images
```
## Список контейнеров
```
docker ps -a
```
## Создание образа из контейнера
```
docker run -it --name image-from-container ubuntu:16.04
cd root
echo mytext > test
ls
cat test
# mytext
exit
```
```
# имя контейнера, затем имя создаваемого образа
docker commit image-from-container myimage
docker images
```
```
docker run -it --rm myimage
cat /root/test
# mytext
exit
```
## Посмотреть как операции были проделаны при создании образа
```
docker history myimage
```
Трудно воспроизводить на другой машине, использование Dockerfile делает создание образов более воспроизводимым

## Создать образ убунту с точкой входа python 3
```
docker commit --change "ENTRYPOINT python3" create-image-from-container my-new-image-with-python
```

## Dockerfile
```
vim Dockerfile
```
```
# Из какого базового образа создаём новый образ
FROM ubuntu:16.04

LABEL maintainer="Etsu"
# Change etrypoint from bash to sh
ENTRYPOINT ["/bin/sh"]
```
### Сборка образа
```
# -t определяет имя создаваемого образа

# обязательный параметр - директория сборки
# все файлы данной директории кэшируются
docker build -t image-from-dockerfile .
docker images
docker run -it --rm image-from-dockerfile
echo $0
```

## Удалить все образы, не помеченные тегами:
```
docker rmi $(docker images | grep '^<none>' | awk '{print $3}')
```
альтернативная команда:
```
docker rmi $(docker images -f "dangling=true" -q)
```
В Dockerfile избегайте команд  apt-get upgrade и  apt-get dist-upgrade, оптимальный синтаксис команды для установки пакетов выглядит так:
```
RUN apt-get update && apt-get install -y \
    bzr \
    cvs \
    git \
    mercurial \
    subversion
```

## Add sudo in Docker
```
FROM ubuntu:12.04

RUN apt-get update && \
      apt-get -y install sudo

RUN useradd -m docker && echo "docker:docker" | chpasswd && adduser docker sudo

USER docker
CMD /bin/bash
```

## My example
```
vim Dockerfile
```
```
FROM ubuntu:16.04

LABEL maintainer="E7su"
RUN apt-get update && apt-get install -y \
    sudo \
    python3 \
    python-pip \
    python3-pip

RUN apt-get install -y  software-properties-common && \
    add-apt-repository ppa:webupd8team/java -y && \
    apt-get update && \
    echo oracle-java7-installer shared/accepted-oracle-license-v1-1 select true | /usr/bin/debconf-set-selections && \
    apt-get install -y oracle-java8-installer

RUN apt-get install -y vim

RUN useradd -m docker && echo "docker:docker" | chpasswd && adduser docker sudo

USER docker
CMD /bin/bash
```

```
docker build -t spark_image .
```
```
docker run -it --rm -v /usr/lib/spark2/spark2/:/usr/lib/spark2/spark2 spark_image 
```


# Сохранить Docker контейнер чтобы поделиться с друзьями
```
docker save django -o django_ing
```

## Remove all stopped containers.
```
docker rm $(docker ps -a -q)
```

## Remove all untagged images
```
docker rmi $(docker images | grep "^<none>" | awk "{print $3}")
```
or
```
docker rmi -f $(docker images --filter "dangling=true" -q --no-trunc)
```

## Check docker-compose
```
docker-compose logs -f grep-celery
```

https://github.com/CentOS/CentOS-Dockerfiles

# Все неработающие контейнеры
```
docker rm $(docker ps -a -q)
```