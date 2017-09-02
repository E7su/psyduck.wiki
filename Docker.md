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

## Install Docker on Debian Jessie  
```
apt-get update  
apt-get install docker.io
```

## Install Docker on Bunsenlabs Hydrogen
```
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

## Install Docker on Debian Jessie  
```
apt-get update  
apt-get install docker.io
```

```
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