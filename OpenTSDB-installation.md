* [Установка HBase в режиме псевдо-кластера](http://www.theserverside.ru/blog/2013/10/20/ustanovka-hbase-v-rezhime-psevdo-klastera.html)
* [HBase Shell commands](http://wiki.apache.org/hadoop/Hbase/Shell)
* [Installing Apache HBase on Ubuntu for Standalone Mode](https://archanaschangale.wordpress.com/2013/08/29/installing-apache-hbase-on-ubuntu-for-standalone-mode)
* [ZooKeeper Getting Started Guide](https://zookeeper.apache.org/doc/r3.1.2/zookeeperStarted.html#sc_InstallingSingleMode)
* [Setup HBase](http://opentsdb.net/setup-hbase.html)
* [OpenTSDB: HTTP API](http://opentsdb.net/docs/build/html/api_http/config.html)
* [OpenTSDB: Configuration](http://opentsdb.net/docs/build/html/user_guide/configuration.html)
* [ls and symlink](http://serverfault.com/questions/115856/how-to-list-symbolic-link-chains) ls -l java
* [opentsdb-docker](https://github.com/PeterGrace/opentsdb-docker/blob/master/Dockerfile)
* [Install Hadoop eco-system singlemode](http://wiki.korotkin.co.il/learn/bigdata/install_hadoop_eco_system_single_mode)
* sudo ln -s /usr/lib/jvm/jdk1.7.0_04 /usr/lib/jvm/latest
* java folder: _$whereis java_
* [How to delete metric](https://github.com/OpenTSDB/opentsdb/issues/337)
* [How to remove (out of order)data from opentsdb](https://groups.google.com/forum/#!topic/opentsdb/mxIGSVn-BKo)

**install Oracle Java 7 (JDK and JRE)**

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java7-installer

**install Oracle Java 8 (JDK and JRE)**

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

**switch between Java**

    sudo update-java-alternatives -s java-8-oracle
    sudo update-java-alternatives -s java-7-oracle

**Добавить в _bashrc_**
* JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")
* HBASE_HOME=/opt/hbase

**HBase**
* wget "http://apache-mirror.rbc.ru/pub/apache/hbase/stable/hbase-0.98.9-hadoop1-bin.tar.gz"
* tar -xzf hbase-0.98.9-hadoop1-bin.tar.gz

**Сборка**
* apt-get install git
* apt-get install dh-autoreconf
* git clone git://github.com/OpenTSDB/opentsdb.git
* ./build.sh
* make install ???
* cp opentsdb/src/opentsdb.conf opentsdb/build

**Настройка окружения**
* mkdir /var/tsdhbase /var/zookepeer
* Утановить LZO
* Сначала maven (apt-get install maven)
* apt-get install ant liblzo2-dev (ant под вопросом, т.к. дальше mvn)
* git clone https://github.com/twitter/hadoop-lzo.git
* mvn clean (test) package
* cp -a ./target/*.jar /opt/hbase/lib/native
* cp -a ./hadoop-lzo-0.4.20-SNAPSHOT.jar /opt/hbase/lib/hadoop-lzo-0.4.20.jar
* http://code.google.com/a/apache-extras.org/p/hadoop-gpl-compression/wiki/FAQ?redir=1
* apt-get install gnuplot

**opentsd.conf**
    tsd.http.staticroot = /opt/opentsdb/build/staticroot
    tsd.http.cachedir = /var/tsdhbase
    tsd.storage.hbase.zk_quorum = 172.16.1.47:2181

**Настройка и запуск**
* export HBASE_HOME=/opt/hbase
* cd /opt/opentsdb
* ./src/create_table.sh
* ./build/tsdb tsd --config=/opt/opentsdb/build/opentsdb.conf
* ./build/tsdb tsd --port=4242 --staticroot=build/staticroot --cachedir=/var/tsdhbase --zkquorum=localhost:2181

    export HBASE_JMX_BASE="-Dcom.sun.management.jmxremote.authenticate=false                                 \
                           -Dcom.sun.management.jmxremote.ssl=false                                          \
                           -Dcom.sun.management.jmxremote.local.only=false                                   \
                           -Djava.rmi.server.hostname=172.16.1.47                                            \
                           -Dcom.sun.management.jmxremote.password.file=$HBASE_HOME/conf/jmxremote.password  \
                           -Dcom.sun.management.jmxremote.access.file=$HBASE_HOME/conf/jmxremote.access"

    #export HBASE_JMX_BASE="-Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false" 
    export HBASE_MASTER_OPTS="$HBASE_MASTER_OPTS $HBASE_JMX_BASE -Dcom.sun.management.jmxremote.port=10101"
    #export HBASE_REGIONSERVER_OPTS="$HBASE_REGIONSERVER_OPTS $HBASE_JMX_BASE -Dcom.sun.management.jmxremote.port=10102"
    # export HBASE_THRIFT_OPTS="$HBASE_THRIFT_OPTS $HBASE_JMX_BASE -Dcom.sun.management.jmxremote.port=10103"
    # export HBASE_ZOOKEEPER_OPTS="$HBASE_ZOOKEEPER_OPTS $HBASE_JMX_BASE -Dcom.sun.management.jmxremote.port=10104"
    # export HBASE_REST_OPTS="$HBASE_REST_OPTS $HBASE_JMX_BASE -Dcom.sun.management.jmxremote.port=10105"
