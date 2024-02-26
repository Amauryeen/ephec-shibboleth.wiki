### Install needed dependecies
```
sudo apt install fail2ban vim wget gnupg ca-certificates openssl ntp --no-install-recommends
```

### Install Java
```
sudo su -
```
```
echo 'JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto' > /etc/environment
source /etc/environment
export JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
echo $JAVA_HOME

wget https://corretto.aws/downloads/resources/17.0.0.35.1/B04F24E3.pub -O /tmp/B04F24E3.pub
gpg --no-default-keyring --keyring /tmp/temp-keyring.gpg --import /tmp/B04F24E3.pub
gpg --no-default-keyring --keyring /tmp/temp-keyring.gpg --export --output /etc/apt/keyrings/amazon-corretto.gpg
rm /tmp/temp-keyring.gpg /tmp/B04F24E3.pub /tmp/temp-keyring.gpg~

echo "deb [signed-by=/etc/apt/keyrings/amazon-corretto.gpg] https://apt.corretto.aws stable main" >> /etc/apt/sources.list.d/amazon-corretto.list
echo "#deb-src [signed-by=/etc/apt/keyrings/amazon-corretto.gpg] https://apt.corretto.aws stable main" >> /etc/apt/sources.list.d/amazon-corretto.list

apt update
apt install -y java-17-amazon-corretto-jdk
java --version
```
The last messages you should see are version information about the Java installation.

### Install Apache and Jetty
```
sudo su -
```
```
apt install apache2

cd /usr/local/src
wget https://repo1.maven.org/maven2/org/eclipse/jetty/jetty-home/11.0.19/jetty-home-11.0.19.tar.gz
tar xzvf jetty-home-11.0.19.tar.gz

ln -nsf jetty-home-11.0.19 jetty-src

useradd -r -M jetty

mkdir -p /opt/jetty
wget https://registry.idem.garr.it/idem-conf/shibboleth/IDP5/jetty-conf/start.ini -O /opt/jetty/start.ini

mkdir /opt/jetty/tmp
chown jetty:jetty /opt/jetty/tmp
chown -R jetty:jetty /opt/jetty /usr/local/src/jetty-src

mkdir /var/log/jetty
mkdir /opt/jetty/logs
chown jetty:jetty /var/log/jetty /opt/jetty/logs

bash -c 'cat > /etc/default/jetty <<EOF
JETTY_HOME=/usr/local/src/jetty-src
JETTY_BASE=/opt/jetty
JETTY_PID=/opt/jetty/jetty.pid
JETTY_USER=jetty
JETTY_START_LOG=/var/log/jetty/start.log
TMPDIR=/opt/jetty/tmp
EOF'

cd /etc/init.d
ln -s /usr/local/src/jetty-src/bin/jetty.sh jetty
cp /usr/local/src/jetty-src/bin/jetty.service /etc/systemd/system/jetty.service

apt install libjakarta-servlet-api-java
cd /opt/jetty
java -jar /usr/local/src/jetty-src/start.jar --add-module=logging-logback
mkdir /opt/jetty/etc
mkdir /opt/jetty/resources
wget "https://registry.idem.garr.it/idem-conf/shibboleth/IDP5/jetty-conf/jetty-requestlog.xml" -O /opt/jetty/etc/jetty-requestlog.xml
wget "https://registry.idem.garr.it/idem-conf/shibboleth/IDP5/jetty-conf/jetty-logging.properties" -O /opt/jetty/resources/jetty-logging.properties
```

Run `systemctl edit --full jetty.service` and edit this line:
```
PIDFile=/opt/jetty/jetty.pid
```

```
systemctl daemon-reload
systemctl enable jetty.service
service jetty start
service jetty check
```

From here, you should find a line showing `Jetty running pid=XXXX`.