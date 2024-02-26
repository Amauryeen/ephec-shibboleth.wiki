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