* To add new user 
```
sudo adduser newuser 
```
 * Install GDebi: 
```
sudo apt install gdebi 
```
* Install OpenJDK 17
```
sudo apt install openjdk-17-jdk
```
* Maven
```
sudo apt install maven
```
* STS
> Download the STS installer package
```
wget https://cdn.spring.io/spring-tools/release/STS4/4.28.0.RELEASE/dist/e4.34/spring-tool-suite-4-4.28.0.RELEASE-e4.34.0-linux.gtk.x86_64.tar.gz
```
```
tar -xzf spring-tool-suite-4-4.28.0.RELEASE-e4.34.0-linux.gtk.x86_64.tar.gz
```
Move the extracted folder to the /opt directory:
```
sudo mv sts-4.28.0.RELEASE /opt/
```
Create a desktop entry for easy access:
```
sudo nano /usr/share/applications/STS.desktop
```
Add the following content to the file:
```
[Desktop Entry]
Name=SpringSource Tool Suite
Comment=Spring Tool Suite
Exec=/opt/sts-4.28.0.RELEASE/SpringToolSuite4
Icon=/opt/sts-4.28.0.RELEASE/icon.xpm
StartupNotify=true
Terminal=false
Type=Application
Categories=Development;IDE;Java;
```
* > **kafka**
```
wget https://dlcdn.apache.org/kafka/3.9.0/kafka_2.12-3.9.0.tgz
```
tar -xvzf kafka_2.12-3.9.0.tgz 
mv kafka_2.12-3.9.0 kafka
Set Up Environment Variables:
```
nano ~/.bashrc
```
> Add the following lines at the end of the file:
```
export KAFKA_HOME=~/kafka/kafka
export PATH=$PATH:$KAFKA_HOME/bin
```
Apply the changes:
```
source ~/.bashrc
```
Start Zookeeper (Kafka requires Zookeeper to run):
```
$KAFKA_HOME/bin/zookeeper-server-start.sh $KAFKA_HOME/config/zookeeper.properties
```

Start Kafka: Open a new terminal and run:

```
$KAFKA_HOME/bin/kafka-server-start.sh $KAFKA_HOME/config/server.properties
```
ESET 
```
wget --no-check-certificate --user=infra_transfer --password=Ecssupport09 https://192.168.76.142/remote.php/webdav/Admin%20Softwares/UBUNTU/PROTECTAgentInstaller.sh
```
```
sudo sh ./PROTECTAgentInstaller.sh   
```
```
telnet esetep.ecsfin.com 222
```