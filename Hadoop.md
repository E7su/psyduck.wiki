```  
            __     __ 
           /  \~~~/  \
     ,----(     ..    )         
    /      \__     __/___  /_______ ______  /___________________ 
   /|         (\  |(  __  __ \  __ `/  __  /_  __ \  __ \__  __ \
  ^ \   /___\  /\ |   _  / / / /_/ // /_/ / / /_/ / /_/ /_  /_/ /
     |__|   |__|-"    /_/ /_/\__,_/ \__,_/  \____/\____/_  .___/ 
                                                        /_/                             
    

                                                      __     __ 
                                                     /  \~~~/  \
                                               ,----(     ..    ) __              __                
                                              /      \__     __/ / /_  ____ _____/ /___  ____  ____ 
                                             /|         (\  |(  / __ \/ __ `/ __  / __ \/ __ \/ __ \
                                            ^ \   /___\  /\ |  / / / / /_/ / /_/ / /_/ / /_/ / /_/ /
                                               |__|   |__|-"  /_/ /_/\__,_/\__,_/\____/\____/ .___/ 
                                                                                           /_/      

```

## Install Hadoop Pseudo
```bash
sudo apt-get update
sudo apt-get install lxc lxc-templates systemd-services cgroup-bin   bridge-utils debootstrap
vim /etc/apt/sources.list.d/cloudera.list 
sudo apt-get update
aptitude search pseudo
apt-cache policy hadoop-conf-pseudo
aptitude purge hadoop-conf-pseudo
aptitude install hadoop-conf-pseudo
```

## Start all
```bash
/etc/init.d/hadoop-hdfs-namenode start
/etc/init.d/hadoop-hdfs-secondarynamenode start
/etc/init.d/hadoop-hdfs-datanode start
/etc/init.d/hadoop-yarn-resourcemanager start
less /var/log/hadoop-yarn/yarn-yarn-resourcemanager-skylake.log 
```

## Install Java
```bash
aptitude search java | grep 7
sudo add-apt-repository ppa:webupd8team/java
aptitude update
aptitude search oracle
aptitude install oracle-java8-installer oracle-java7-installer

ls -la /usr/bin/java
ls -la /etc/alternatives/java
ls -la /usr/lib/jvm/
java -version
```

## Start namenode
```bash
wget www.us.apache.org/dist/hadoop/common/hadoop-1.0.3/hadoop-1.0.3-bin.tar.gz
sudo aptitude update
/etc/init.d/hadoop-hdfs-namenode start
/etc/init.d/hadoop-hdfs-datanode status
less /var/log/hadoop-hdfs/hadoop-hdfs-namenode-skylake.log
mkdir -p $HADOOP_HOME/dfs/name/data
vim /etc/hadoop/conf/hdfs-site.xml
```

## Start Yarn's resourcemanager
```bash
/etc/init.d/hadoop-yarn-resourcemanager start
/etc/init.d/hadoop-yarn-resourcemanager status
less /var/log/hadoop-yarn/yarn-yarn-resourcemanager-skylake.log 
vim /etc/hadoop/conf/yarn-site.xml 
```

## Start Flink's application on Yarn
```bash
export HADOOP_CONF_DIR=/etc/hadoop/conf

mvn package && /home/temp/flink-1.2.0/bin/flink run --class TestRecordsCounter --classpath file:///home/temp/flink-1.2.0/lib/ --jobmanager yarn-cluster -yn 2 ./target/test-1.0-SNAPSHOT-jar-with-dependencies.jar
```

## Tmp
```bash
ip a
ls -la /var/lib/hadoop-hdfs/cache/hdfs/dfs/name/in_use.lock
netstat -tlnp | grep 80
echo $?
ps fax | grep 24659
telnet localhost 9092

cd /etc/hadoop/conf
grep -r yarn.nodemanager.local-dir ./
vim ./yarn-site.xml 
ls -la /var/lib/hadoop-yarn/cache/yarn/nm-local-dir/

sudo -u hdfs hadoop fs -mkdir -p /var/log/hadoop-yarn
sudo -u hdfs hadoop fs -chown yarn:mapred /var/log/hadoop-yarn
hostname -f
export YARN_RESOURCEMANAGER_OPTS="-Xmx64m"

vim /etc/hadoop/conf/hadoop-env.sh 
vim ./yarn-env.sh
vim ./log4j.properties 
vim /usr/lib/hadoop-yarn/sbin/yarn-daemon.sh
vim /etc/init.d/

java -version
dpkg -l
```

## Kill Yarn application
```bash
yarn application --kill application_1495181670677_0002
```

## Java update alternatives
```bash
ps fax | grep java
/usr/lib/jvm/default-java/bin/java
/usr/lib/jvm/default-java/bin/java -version
update-alternatives 
update-alternatives --list lava
update-alternatives --set java /usr/lib/jvm/java-8-oracle/jre/bin/java
```

## Disable HDFS Permissions for Hadoop Development
```bash
vim /etc/hadoop-0.20/conf.empty/hdfs-site.xml 
```
```xml
  <property>
    <name>dfs.permissions</name>
    <value>false</value>
  </property>
```


## START
```
/usr/lib/spark2/conf/hive-site.xml
/etc/hadoop/conf/yarn-site.xml
/etc/hadoop/conf.cloudera.yarn/core-site.xml
hadoop -version
# spark version
vim /usr/lib/spark2/RELEASE
```

Diagnostic Messages for this Task:
Error: Java heap space

FAILED: Execution Error, return code 2 from org.apache.hadoop.hive.ql.exec.mr.MapRedTask
```
yarn.nodemanager.vmem-check-enabled=false
yarn.nodemanager.pmem-check-enabled=false
```
[Old cloudera](http://archive-primary.cloudera.com/cdh5/cdh/5/)

# Hive
```
show databases;
use <<database_name>>;
show tables;
show create table <<table_name>>;
show describe table <<table_name>>;
```
## Load data from HDFS to Hive
```
load data inpath <<'specify inputpath'>> into table <<tablename>>; 
```

## Get count of partitions
```
hive -e "show partitions <<database_name>>.<<table_name>>" > tmp
wc -l tmp
```
## Parameters
```
set hive.exec.dynamic.partition=true;
set hive.exec.dynamic.partition.mode=nonstrict;
set hive.exec.max.dynamic.partitions=300000;
set hive.exec.max.dynamic.partitions.pernode=30000;
set hive.exec.max.created.files=100000;
set hive.exec.parallel=true;
set hive.enforce.bucketing=true;
set hive.enforce.sorting=true;
set hive.groupby.orderby.position.alias=true;
set hive.groupby.skewindata=true;
set hive.optimize.bucketmapjoin = true;
set hive.optimize.bucketmapjoin.sortedmerge = true;
set hive.optimize.index.filter=true;
set hive.optimize.sort.dynamic.partition=true;
set hive.optimize.insert.dest.volume=true; -- Hive 1.0+
set hive.stats.dbclass=fs;
set hive.stats.fetch.column.stats=true;
set hive.stats.fetch.partition.stats=true;
set hive.stats.autogather=true;

set mapreduce.job.reduce.slowstart.completedmaps=0.9;
set mapreduce.map.memory.mb=4916;
set mapreduce.map.java.opts=-Xmx3686m;
set mapreduce.reduce.memory.mb=4916;
set mapreduce.reduce.java.opts=-Xmx3686m;
set mapreduce.task.io.sort.mb=1536;

set yarn.app.mapreduce.am.command-opts=-Xmx3072m;
set yarn.app.mapreduce.am.resource.mb=4096;
set yarn.nodemanager.resource.memory-mb=36864;
set yarn.nodemanager.vmem-pmem-ratio=4;
set yarn.nodemanager.vmem-check-enabled=false;
set yarn.nodemanager.pmem-check-enabled=false;
set yarn.scheduler.minimum-allocation-mb=2048;
set yarn.scheduler.maximum-allocation-mb=36864;
```

## Export env for Spark-SQL
```
export YARN_CONF_DIR=/etc/hadoop/conf
export HADOOP_CONF_DIR=/etc/hadoop/conf
export SPARK_HOME=/usr/lib/spark2 
```

For w! (/usr/bin/spark2-submit: строка 27: /usr/bin/spark-class: Нет такого файла или каталога):
```
export HADOOP_CONF_DIR=share/doc/hadoop/api/org/apache/hadoop/conf
export SPARK_HOME=/usr/lib/spark2
/spark2$ spark2-submit --version
```

## For Spark-SQL if java.io.IOException: Not a file: hdfs:// ...
```
set mapreduce.input.fileinputformat.input.dir.recursive=true
```

### Start Spark-SQL
```
./spark-sql --master yarn
```

### Spark-sql like Hive
```
"spark.executor.instances": "17",
"spark.executor.cores": "1",
"spark.executor.memory": "6g",
"spark.sql.shuffle.partitions": "90",
"spark.task.cpus": "1"
```

## Check OpenBLAS on Spark
- Install OpenBLAS
  - `yum install libgfortran`
  - Note: OpenBLAS contains *both* BLAS and LAPACK routines.  So in the end, we can create softlinks for the standard BLAS and LAPACK shared library locations.
  - Download from Github: https://github.com/xianyi/OpenBLAS
  - `make`
  - `make install`
  - Create links:
      ```
      ln -sf /opt/OpenBLAS/lib/libopenblas.so /opt/OpenBLAS/lib/libblas.so
      ln -sf /opt/OpenBLAS/lib/libopenblas.so /opt/OpenBLAS/lib/libblas.so.3
      ln -sf /opt/OpenBLAS/lib/libopenblas.so /opt/OpenBLAS/lib/liblapack.so
      ln -sf /opt/OpenBLAS/lib/libopenblas.so /opt/OpenBLAS/lib/liblapack.so.3
      ln -sf /opt/OpenBLAS/lib/libopenblas.so /usr/lib64/libblas.so
      ln -sf /opt/OpenBLAS/lib/libopenblas.so /usr/lib64/libblas.so.3
      ln -sf /opt/OpenBLAS/lib/libopenblas.so /usr/lib64/liblapack.so
      ln -sf /opt/OpenBLAS/lib/libopenblas.so /usr/lib64/liblapack.so.3
      ```
      
  - Test if setup properly:
    - `./bin/spark-shell`
        ```python
        import com.github.fommil.netlib.BLAS
        println(BLAS.getInstance().getClass().getName())
        ```
      
    - Should output `com.github.fommil.netlib.NativeSystemBLAS`.
    - `ps aux | grep spark`
    - Grab PID of actual java process for Spark
    - `lsof -p PID | grep 'blas'`
    - Should be pointing to OpenBLAS.


## Create test table with multiple partitions
### create table from file
```sql
CREATE EXTERNAL TABLE IF NOT EXISTS test.test_data_input
(
id int,
col2 string,
col3 string
)

ROW FORMAT DELIMITED
FIELDS TERMINATED BY '|'
LINES TERMINATED BY '\n'
STORED AS TEXTFILE
LOCATION '/etl/data_test';
```

### create partitioned table
```sql
CREATE TABLE test.test_data_orc
(
id int,
col2 string,
col3 string
) PARTITIONED BY (part1 string, part2 string)
stored as orc;
```

### insert table to table
```sql
INSERT INTO TABLE test.test_data_orc PARTITION(part1, part2)
SELECT
 id,
 col2,
 col3,
 col2 as part1,
 col3 as part2
FROM test.test_data_input;
```

[Install Hadoop](https://archive.cloudera.com/cdh5/cdh/5/hadoop/hadoop-project-dist/hadoop-common/SingleCluster.html)

## Change format
```sql
ALTER TABLE database_name.table_name set SERDEPROPERTIES ('serialization.format' = '1');
```

## Add column
```sql
ALTER TABLE table_name ADD COLUMNS (`column_name` int);
```

[https://spark.apache.org/docs/latest/monitoring.html#metrics](Spark Metrics)
```
# Enable Graphite
*.sink.graphite.class=org.apache.spark.metrics.sink.GraphiteSink
*.sink.graphite.host=hostname
*.sink.graphite.port=port
*.sink.graphite.period=10
*.sink.graphite.prefix=super.mega.prefix
```
##И добавить магическую строчку в $SPARK_HOME/conf/spark-defaults.conf
```
spark.metrics.namespace ${spark.app.name}
```


# Presto
## Run presto
```
cd presto-PRESTO_WORKER
./bin/launcher --config ./etc/worker.config.properties --data-dir /var/lib/presto run
```

## Compile Apache Hadoop on Linux
http://www.ercoppa.org/posts/how-to-compile-apache-hadoop-on-ubuntu-linux.html

# Get list of the alive DataNodes
```
yarn node -list
```

## Hadoop Metrics Filtering
http://blog.shmuma.ru/2014/10/31/hadoop-metrics-filtering/

# HBase
```
echo "balance_switch true" | hbase shell
curl mymachine:60030/rs-status | grep -i regionbaseinfo -A 100
echo "scan 'mytable', {STARTROW=>'mykey', LIMIT=>4}" | hbase shell
```