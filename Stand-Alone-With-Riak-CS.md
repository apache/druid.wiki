This page describes how to use Riak-CS for deep storage instead of S3.  We are still setting up some of the peripheral stuff (file downloads, etc.).

This guide provided by Pablo Nebrara, thanks!

## The VMWare instance

A VMWare [image](http://static.druid.io/artifacts/vmware/druid_riak.tgz) built according to the instructions below has also been provided by Pablo Nebrara.

The provided vmware machine has access with the following credentials:

username: root
password: riakdruid


## The Setup

We started with a minimal CentOS installation but you can use any other compatible installation. The steps to follow are:

1. Install `CentOS-6.4-x86_64-minimal.iso` or your favorite Linux OS (if you use a different OS, some of the installation instructions for peripheral services might differ, please adjust them according to the system you are using).

1. Configure the network. We used dhcp executing:
    dhclient eth0

1. Disable firewall for now
    service iptables stop
    chkconfig iptables off

1. Install necessary software with yum
    yum install java-1.7.0-openjdk-devel git wget mysql-server

1. Installing kafka and zookeeper:
    wget http://apache.rediris.es/incubator/kafka/kafka-0.7.2-incubating/kafka-0.7.2-incubating-src.tgz
    tar zxvf kafka-0.7.2-incubating-src.tgz
    pushd kafka-0.7.2-incubating-src/
    ./sbt update 
    ./sbt package
    mkdir -p /var/lib/kafka
    rsync -a * /var/lib/kafka/
    popd

1. Clone the git repository for druid and checkout a "stable" tag. In this case I am using the madvertise fork because of kafka 7.2 but you could use any other
    git clone https://github.com/metamx/druid.git
    git checkout druid-0.3.27.2

1. Install maven
    wget http://apache.rediris.es/maven/maven-3/3.0.5/binaries/apache-maven-3.0.5-bin.tar.gz
    tar xzf apache-maven-3.0.5-bin.tar.gz -C /usr/local
    pushd /usr/local
    sudo ln -s apache-maven-3.0.5 maven
    popd
    cat "export M2_HOME=/usr/local/maven" >> /etc/profile.d/maven.sh
    cat "export PATH=${M2_HOME}/bin:${PATH}" >> /etc/profile.d/maven.sh
    source /etc/profile.d/maven.sh

1. Build druid with:
    pushd druid	
    export LANGUAGE=C
    export LC_MESSAGE=C
    export LC_ALL=C
    export LANG=en_US
    ./build.sh
    mkdir -p /var/lib/druid/app
    cp ./druid-services/target/druid-services-*-selfcontained.jar /var/lib/druid/app
    ln -s /var/lib/druid/app/druid-services-*-selfcontained.jar /var/lib/druid/app/druid-services.jar
    popd

1. Install s3cmd to manage riak s3

    wget http://downloads.sourceforge.net/project/s3tools/s3cmd/1.5.0-alpha3/s3cmd-1.5.0-alpha3.tar.gz
    tar xzvf s3cmd-1.5.0-alpha3.tar.gz
    cd s3cmd-1.5.0-alpha3
    cp -r s3cmd S3 /usr/local/bin/

1. Install erlang

    wget http://binaries.erlang-solutions.com/rpm/centos/6/x86_64/esl-erlang-R15B01-1.x86_64.rpm
    yum localinstall esl-erlang-R15B01-1.x86_64.rpm

1. Install riak, riak-cs and stanchion.  Note: riak-cs-control is optional

    wget http://s3.amazonaws.com/downloads.basho.com/riak/1.3/1.3.1/rhel/6/riak-1.3.1-1.el6.x86_64.rpm
    wget http://s3.amazonaws.com/downloads.basho.com/riak-cs/1.3/1.3.1/rhel/6/riak-cs-1.3.1-1.el6.x86_64.rpm
    wget http://s3.amazonaws.com/downloads.basho.com/stanchion/1.3/1.3.1/rhel/6/stanchion-1.3.1-1.el6.x86_64.rpm
    wget http://s3.amazonaws.com/downloads.basho.com/riak-cs-control/1.0/1.0.0/rhel/6/riak-cs-control-1.0.0-1.el6.x86_64.rpm
    yum localinstall riak-*.rpm stanchion-*.rpm

1. Add this line to /etc/hosts

    cat "127.0.0.1   s3.amazonaws.com bucket.s3.amazonaws.com druid-riak" >> /etc/hosts

NOTE: the hostname of the server we setup is druid-riak. Replace with yours.
NOTE: the bucket name in this case is "bucket", but you might need to update it to your bucket name if you want to use a different bucket name.

* Start MySQL server

    service mysqld start
    chkconfig mysqld on
    /usr/bin/mysqladmin -u root password 'riakdruid'

NOTE: If you don't like "riakdruid" as your password, feel free to change it around.
NOTE: If you have used root user to connect to database. It should be changed by other user but I have used this one to simplify it


* Replace some files with the attached one: initscript, configurations files ....
cd /
tar xzvf files.tgz 
cd


* Change some parameters:

cat >> /etc/security/limits.conf <<- _RBEOF_
# ulimit settings for Riak CS
root soft nofile 65536
root hard nofile 65536
riak soft nofile 65536
riak hard nofile 65536
_RBEOF_

ulimit -n 65536

* Starting services:

/etc/init.d/riak start 
/etc/init.d/riak-cs start
/etc/init.d/stanchion start


* To check riak you can execute:

riak-admin member-status

* Creating s3 user:

curl -H 'Content-Type: application/json' -X POST http://127.0.0.1:8088/riak-cs/user --data '{"email":"example@domain.com", "name":"admin"}'

* I got the following result:

{"email":"example@domain.com","display_name":"example","name":"admin","key_id":"DOXKZYR_QM2S-7HSKAEU","key_secret":"GtvVJow068RM-_viHIYR9DWMAXsFcL1SmjuNfA==","id":"4c5b5468c180f3efafd531b6cd8e2bb24371d99640aad5ced5fbbc0604fc473d","status":"enabled"} 

* You must copy key_id and key_secret

* Stop services:

/etc/init.d/riak-cs stop
/etc/init.d/stanchion stop
/etc/init.d/riak stop

* Replace the key and secret for the proper files with the following commands:

sed -i 's/<%=[ ]*@key_id[ ]*%>/DOXKZYR_QM2S-7HSKAEU/' /etc/riak-cs/app.config /etc/riak-cs-control/app.config /etc/stanchion/app.config /etc/druid/config.sh /etc/druid/base.properties /root/.s3cfg
sed -i 's/<%=[ ]*@key_secret[ ]*%>/GtvVJow068RM-_viHIYR9DWMAXsFcL1SmjuNfA==/' /etc/riak-cs/app.config /etc/riak-cs-control/app.config /etc/stanchion/app.config /etc/druid/config.sh /etc/druid/base.properties /root/.s3cfg
* Avoid more user creation anonimously

sed 's/{[ ]*anonymous_user_creation[ ]*,[ ]*true[ ]*}/{anonymous_user_creation, false}/' /etc/riak-cs/app.config |grep anonymous_user_creation

* Restarting services:

/etc/init.d/riak start
/etc/init.d/riak-cs start
/etc/init.d/stanchion start


* Creating proper bucket. The example name and in config files is "bucket"
s3cmd mb s3://bucket

* You can check the bucket is created with:
s3cmd ls

* Start zookeeper and kafka

/etc/init.d/zookeeper start
/etc/init.d/kafka start

* Creating zk paths:

rb_create_zk_paths.sh

* Start druid
/etc/init.d/druid_master start
/etc/init.d/druid_realtime start
/etc/init.d/druid_broker start
/etc/init.d/druid_compute start










