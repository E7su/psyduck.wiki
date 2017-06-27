## 

## Install Zeppelin
-[Download Zeppelin](https://zeppelin.apache.org/download.html)
-[Install Zeppelin](http://zeppelin.apache.org/docs/0.7.2/install/install.html)

## Zeppelin env variables
```bash
vim /usr/lib/zeppelin/conf/zeppelin-env.sh
```

## Start Zeppelin
```bash
cd /usr/lib/zeppelin
bin/zeppelin-daemon.sh start
bin/zeppelin-daemon.sh upstart
```

## Configs
```bash
vim /usr/lib/zeppelin/conf/zeppelin-site.xml
vim /usr/lib/zeppelin/conf/shiro.ini
```

## Notebook Storage in local Git repository
```bash
vim /usr/lib/zeppelin/conf/zeppelin-site.xml
```
```xml
<property>
  <name>zeppelin.notebook.storage</name>
  <value>org.apache.zeppelin.notebook.repo.GitNotebookRepo</value>
  <description>notebook persistence layer implementation</description>
</property>
```