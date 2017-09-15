```                                                                                                                                                                                                                         
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyysso+/:--.```      ``.-:/+osyyyyyyyyyyyyyyyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyso+:-`                           `-/oyyyyyyyyyyyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyys+:.                                     `:+syyyyyyyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyys/-                                            `:syyyyyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyys/.                                                  :syyyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyys+-                                                       /yyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyo:`                                                          :yyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyys+.                ``.--:::::-.`                                 +yy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyys:`           `.:/+oo+/:--.`                                       .yy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy+-         `.:+so+:-`                                                 yy
yyyyyyyyyyyyyyyyyyyyyyyo.`.oys/`       `-/os+:-`                                                      yy
yyyyyyyyyyyyyyyyyyyyyy+  `:+:      `-/os+:.                                                          .yy
yyyyyyyyyyyyyyyyyyyyyy..++-     ./os+:.                          ```                                 /yy
yyyyyyyyyyyyyyyyyyyyyyo+.    -+so:.                      `.-:::-.`                                  `syy
yyyyyyyyyyyyyyyyyyyys/`   -+s+-`                   `.:/++/:.                                        +yyy
yyyyyyyyyyyyyyyyyyy+`  ./o/.                  .-/+oo/-.                                            /yyyy
yyyyyyyyyyyyyyyyyo.  :+:.                `-/oso/-.                                                :yyyyy
yyyyyyyyyyyyyyyy+  .-`               .:+oo/:.                        `.`                         /yyyyyy
yyyyyyyyyyyyyyy/                `-/+o+:.`                        `-/:.                         `+yyyyyyy
yyyyyyyyyyyyyyo             `-/oo/-`                          .:+/-                           .syyyyyyyy
yyyyyyyyyyyyyy.          -/++:.                          `.:+o/-             .`             `/yyyyyyyyyy
yyyyyyyyyyyyyo       `://-`                          .:/os+:.              -/.             :syyyyyyyyyyy
yyyyyyyyyyyyy+    `.--`                        `.:/oso/:.               .//.             :syyyyyyyyyyyyy
yyyyyyyyyyyyy+                            `-:+oso/:.                 .::-             ./syyyyyyyyyyyyyyy
yyyyyyyyyyysss.                      .-/oss+/-.                   `.-.            `-/syyyyyyyyyyyyyyyyyy
yyyyyyys+:. `oo`               .-/+++/:-.                    `-:///////////:  .-/oyyyyyyyyyyyyyyyyyyyyyy
yyyso:.   `.-/ys:          `.---.`                       `.://:-.-:://////-sosyyyyyyyyyyyyyyyyyyyyyyyyyy
yy/--:/ossyyyyyyys:`                               `.-:++/:.  ````......` /yyyyyyyyyyyyyyyyyyyyyyyyyyyyy
yyyyyyyyyyyyyyyyyyyyo/-`                        :+//:-`    `.--:////::::-`syyyyyyyyyyyyyyyyyyyyyyyyyyyyy
yyyyyyyyyyyyyyyyyyyyyyyyso/:-.``      ```...--::os//::::::::::::::::////+oyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy
yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy

```

## Install Zeppelin
[Download Zeppelin](https://zeppelin.apache.org/download.html)

[Install Zeppelin](http://zeppelin.apache.org/docs/0.7.2/install/install.html)
[Build Zeppelin from source](http://zeppelin.apache.org/docs/snapshot/install/build.html)

## Zeppelin env variables
```bash
vim /usr/lib/zeppelin/conf/zeppelin-env.sh
```
```bash
export SPARK_HOME=/usr/lib/spark2 
export HADOOP_CONF_DIR=/etc/hadoop/conf
export PYSPARK_PYTHON=/usr/bin/python3 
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

## After build tar will be here
```
cd zeppelin-distribution/target/
ls zeppelin-0.8.0-SNAPSHOT.tar.gz
``