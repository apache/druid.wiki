[[Loading Your Data]] and [[Querying Your Data]] contain recipes to boot a small druid cluster on localhost. Here we will boot a small cluster on EC2.

```bash
# Download the EC2 tools from http://aws.amazon.com/developertools/351
# unzip ec2-api-tools.zip
# cd ec2-api-tools-*
# 
# # Setup environment for ec2-api-tools
# export EC2_HOME=`pwd`
# echo "EC2_HOME=`pwd`" >> ~/.bash_profile
# echo 'export PATH=$PATH:$EC2_HOME/bin' >> ~/.bash_profile
# source ~/.bash_profile

export AWS_ACCESS_KEY=
export AWS_SECRET_KEY=

# Create a keypair for our servers
ec2-create-keypair druid-keypair > druid-keypair
chmod 0600 druid-keypair
mv druid-keypair ~/.ssh/

# Create a security group for our servers
ec2-create-group druid-group -d "Druid Cluster"

# Create rules that allow necessary services in our group
# SSH from outside
ec2-authorize druid-group -P tcp -p 22
# Enable all traffic within group
ec2-authorize druid-group -P tcp -p 1-65535 -o druid-group
ec2-authorize druid-group -P udp -p 1-65535 -o druid-group

# Use ami ami-e7582d8e - Alestic Ubuntu 12.04 us-east
ec2-run-instances ami-e7582d8e -n 1 -g druid-group -k druid-keypair --instance-type m1.small
ec2-describe-instances

# Get hostname and ssh with the key we created, and ssh there
INSTANCE_ADDRESS=`ec2-describe-instances|grep 'INSTANCE'|cut -f4` && echo $INSTANCE_ADDRESS
ssh -i ~/.ssh/druid-keypair -o StrictHostKeyChecking=no ubuntu@${INSTANCE_ADDRESS} <<\EOI
  # Install dependencies - mysql and Java, and setup druid db
  export DEBIAN_FRONTEND=noninteractive
  sudo apt-get -q -y install mysql-server

  # Is localhost expected with multi-node?
  mysql -u root -e "GRANT ALL ON druid.* TO 'druid'@'localhost' IDENTIFIED BY 'diurd'; CREATE database druid;"

  # Setup Oracle Java
  sudo apt-get purge openjdk*
  sudo rm /var/lib/dpkg/info/oracle-java7-installer*
  sudo apt-get purge oracle-java7-installer*
  sudo rm /etc/apt/sources.list.d/*java*
  sudo apt-get update
  sudo add-apt-repository -y ppa:webupd8team/java
  sudo apt-get update
  
  # Setup yes answer to license question
  echo debconf shared/accepted-oracle-license-v1-1 select true | sudo debconf-set-selections
  echo debconf shared/accepted-oracle-license-v1-1 seen true | sudo debconf-set-selections
  sudo apt-get -y install oracle-java7-installer
  
  # Logout
  exit
EOI
  
# Clone and work with druid-test-harness
git clone git@github.com:rjurney/druid-test-harness.git
cd druid-test-harness
# edit env-cluster.sh and fill in S3 bucket name and AWS access keys
cd ..
tar -cvzf druid-test-harness.tgz druid-test-harness/
scp -i ~/.ssh/druid-keypair druid-test-harness.tgz ubuntu@`ec2-describe-instances|grep 'INSTANCE'|cut -f4`:
ssh -i ~/.ssh/druid-keypair ubuntu@`ec2-describe-instances|grep 'INSTANCE'|cut -f4`
  tar -xvzf druid-test-harness.tgz
  cd druid-test-harness
  ./01-start-zookeeper.sh
  ./02-start-kafka.sh
  ./03-start-druid-master.sh
  ./04-start-druid-realtime.sh
  ./05-start-druid-compute.sh
  ./06-start-druid-broker.sh
  ./07-start-firehose.sh
  ./08-run-queries.sh
  ./08-run-queries.sh f

# Automated Kafka setup
curl http://static.druid.io/artifacts/kafka-0.7.2-incubating-bin.tar.gz -o /tmp/kafka-0.7.2-incubating-bin.tar.gz
tar -xvzf /tmp/kafka-0.7.2-incubating-bin.tar.gz
cd kafka-0.7.2-incubating-bin
cat config/zookeeper.properties
bin/zookeeper-server-start.sh config/zookeeper.properties &
# in a new console
bin/kafka-server-start.sh config/server.properties &

# Now start a realtime node
java -Xmx256m -Duser.timezone=UTC -Dfile.encoding=UTF-8 -Ddruid.realtime.specFile=config/realtime/realtime.spec -classpath lib/druid-services-0.5.5-SNAPSHOT-selfcontained.jar:config/realtime com.metamx.druid.realtime.RealtimeMain

# And a master node
java -Xmx256m -Duser.timezone=UTC -Dfile.encoding=UTF-8 -classpath lib/druid-services-0.5.5-SNAPSHOT-selfcontained.jar:config/master com.metamx.druid.http.MasterMain

# And a compute node
java -Xmx256m -Duser.timezone=UTC -Dfile.encoding=UTF-8 -classpath lib/druid-services-0.5.5-SNAPSHOT-selfcontained.jar:config/compute com.metamx.druid.http.ComputeMain

# And a broker node
java -Xmx256m -Duser.timezone=UTC -Dfile.encoding=UTF-8 -classpath lib/druid-services-0.5.5-SNAPSHOT-selfcontained.jar:config/broker com.metamx.druid.http.BrokerMain

```