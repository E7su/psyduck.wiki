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
