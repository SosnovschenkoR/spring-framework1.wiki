install Oracle Java 7 (JDK and JRE)

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java7-installer

install Oracle Java 8 (JDK and JRE)

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

switch between Java

    sudo update-java-alternatives -s java-8-oracle
    sudo update-java-alternatives -s java-7-oracle

* [Установка HBase в режиме псевдо-кластера](http://www.theserverside.ru/blog/2013/10/20/ustanovka-hbase-v-rezhime-psevdo-klastera.html)
* [ls and symlink](http://serverfault.com/questions/115856/how-to-list-symbolic-link-chains) ls -l java
*  sudo ln -s /usr/lib/jvm/jdk1.7.0_04 /usr/lib/jvm/latest
* .bashrc JAVA_HOME=$(readlink -f /usr/bin/java | sed "s:bin/java::")
* java folder: 
_$whereis java_
* shutdown -r now
* https://zookeeper.apache.org/doc/r3.1.2/zookeeperStarted.html#sc_InstallingSingleMode

* выполнить _apt-get install dh-autoreconf_ перед сборкой OpenTSDB
* cp opentsdb/src/opentsdb.conf opentsdb/build
* mkdir /tmp/opentsdb
* export HBASE_HOME=/opt/hbase
* Утановить LZO
* Сначала maven (apt-get install maven2)
* apt-get install ant liblzo2-dev (ant под вопросом, т.к. дальше mvn)
* git clone git://github.com/twitter/hadoop-lzo.git
* mvn clean test
* http://code.google.com/a/apache-extras.org/p/hadoop-gpl-compression/wiki/FAQ?redir=1