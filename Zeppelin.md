## 

## Install Zeppelin
```
https://zeppelin.apache.org/download.html
http://zeppelin.apache.org/docs/0.7.2/install/install.html
```

## Zeppelin env variables
```
vim /usr/lib/zeppelin/conf/zeppelin-env.sh
```

## Start Zeppelin
```
cd /usr/lib/zeppelin
bin/zeppelin-daemon.sh start
bin/zeppelin-daemon.sh upstart
```

## Configs
```
vim /usr/lib/zeppelin/conf/zeppelin-site.xml
vim /usr/lib/zeppelin/conf/shiro.ini
```

## Notebook Storage in local Git repository
```
vim /usr/lib/zeppelin/conf/zeppelin-site.xml
```
```
<property>
  <name>zeppelin.notebook.storage</name>
  <value>org.apache.zeppelin.notebook.repo.GitNotebookRepo</value>
  <description>notebook persistence layer implementation</description>
</property>
```