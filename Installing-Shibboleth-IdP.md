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
apt install -y apache2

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

apt install -y libjakarta-servlet-api-java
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

### Install Shibboleth IdP
```
sudo su -
```
```
cd /usr/local/src
wget https://shibboleth.net/downloads/identity-provider/5.0.0/shibboleth-identity-provider-5.1.1.tar.gz
tar -xzf shibboleth-identity-provider-5.*.tar.gz

wget https://shibboleth.net/downloads/identity-provider/5.0.0/shibboleth-identity-provider-5.1.1.tar.gz.asc
wget https://shibboleth.net/downloads/PGP_KEYS
gpg --import /usr/local/src/PGP_KEYS
gpg --verify /usr/local/src/shibboleth-identity-provider-5.0.0.tar.gz.asc /usr/local/src/shibboleth-identity-provider-5.0.0.tar.gz

cd /usr/local/src/shibboleth-identity-provider-5.*/bin
bash install.sh --hostName $(hostname -f)
```

You are now prompted to install, it should look as follow:
```
Installation Directory: [/opt/shibboleth-idp] ?

INFO  - New Install.  Version: 5.0.0
INFO  - Creating idp-signing, CN = idp.shibboleth.lab URI = https://idp.shibboleth.lab/idp/shibboleth, keySize=3072
INFO  - Creating idp-encryption, CN = idp.shibboleth.lab URI = https://idp.shibboleth.lab/idp/shibboleth, keySize=3072
INFO  - Creating backchannel keystore, CN = idp.shibboleth.lab URI = https://idp.shibboleth.lab/idp/shibboleth, keySize=3072
INFO  - Creating Sealer KeyStore
INFO  - No existing versioning property, initializing...
SAML EntityID: [https://idp.shibboleth.lab/idp/shibboleth] ?

Attribute Scope: [shibboleth.lab] ?

INFO  - Initializing OpenSAML using the Java Services API
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2001/04/xmlenc#ripemd160
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2001/04/xmldsig-more#hmac-ripemd160
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2001/04/xmldsig-more#rsa-ripemd160
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2007/05/xmldsig-more#sha1-rsa-MGF1
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2007/05/xmldsig-more#sha224-rsa-MGF1
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2007/05/xmldsig-more#sha256-rsa-MGF1
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2007/05/xmldsig-more#sha384-rsa-MGF1
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2007/05/xmldsig-more#sha3-224-rsa-MGF1
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2007/05/xmldsig-more#sha3-256-rsa-MGF1
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2007/05/xmldsig-more#sha3-384-rsa-MGF1
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2007/05/xmldsig-more#sha3-512-rsa-MGF1
INFO  - Algorithm failed runtime support check, will not be usable: http://www.w3.org/2007/05/xmldsig-more#sha512-rsa-MGF1
INFO  - Creating Metadata to /opt/shibboleth-idp/metadata/idp-metadata.xml
INFO  - Rebuilding /opt/shibboleth-idp/war/idp.war, Version 5.0.0
INFO  - Initial populate from /opt/shibboleth-idp/dist/webapp to /opt/shibboleth-idp/webpapp.tmp
INFO  - Overlay from /opt/shibboleth-idp/edit-webapp to /opt/shibboleth-idp/webpapp.tmp
INFO  - Creating war file /opt/shibboleth-idp/war/idp.war
```
```
mkdir /opt/shibboleth-idp/edit-webapp/WEB-INF
cp /opt/shibboleth-idp/dist/webapp/WEB-INF/web.xml /opt/shibboleth-idp/edit-webapp/WEB-INF/web.xml
bash /opt/shibboleth-idp/bin/build.sh
```

### Generate SSL credentials
```
sudo su -
```
```
cd /tmp
openssl genrsa -out idp.shibboleth.lab.key 2048
openssl req -new -key idp.shibboleth.lab.key -out idp.shibboleth.lab.csr
openssl x509 -req -days 365 -in idp.shibboleth.lab.csr -signkey idp.shibboleth.lab.key -out idp.shibboleth.lab.crt
mv idp.shibboleth.lab.key /etc/ssl/private
mv idp.shibboleth.lab.crt /etc/ssl/certs
rm idp.shibboleth.lab.csr

wget -O /etc/ssl/certs/GEANT_OV_RSA_CA_4.pem https://crt.sh/?d=2475254782
wget -O /etc/ssl/certs/SectigoRSAOrganizationValidationSecureServerCA.crt https://crt.sh/?d=924467857
cat /etc/ssl/certs/SectigoRSAOrganizationValidationSecureServerCA.crt >> /etc/ssl/certs/GEANT_OV_RSA_CA_4.pem
rm /etc/ssl/certs/SectigoRSAOrganizationValidationSecureServerCA.crt

chmod 400 /etc/ssl/private/$(hostname -f).key
chmod 644 /etc/ssl/certs/$(hostname -f).crt
```

### Configure Apache
```
sudo su -
```
```
mkdir /var/www/html/$(hostname -f)
chown -R www-data: /var/www/html/$(hostname -f)
echo '<h1>It Works!</h1>' > /var/www/html/$(hostname -f)/index.html

a2enmod proxy_http ssl headers alias include negotiation
a2dissite 000-default.conf default-ssl
systemctl restart apache2.service
```

### Configure Jetty
```
sudo su-
```
```
mkdir /opt/jetty/webapps
wget "https://registry.idem.garr.it/idem-conf/shibboleth/IDP5/jetty-conf/idp.xml" -O /opt/jetty/webapps/idp.xml

cd /opt/shibboleth-idp
chown -R jetty logs/ metadata/ credentials/ conf/ war/

service jetty restart
```

### Configure Apache as the front-end of Jetty
```
sudo su -
```
```
wget https://registry.idem.garr.it/idem-conf/shibboleth/IDP5/apache-conf/idp.example.org.conf -O /etc/apache2/sites-available/$(hostname -f).conf
nano /etc/apache2/sites-available/$(hostname -f).conf
```
You must now edit and replace all occurrences of `example.org` to `shibboleth.lab`.
Once that is done, you may resume:
```
a2ensite $(hostname -f).conf
systemctl reload apache2.service
```

### Configure the Directory Connection using LADP
```
sudo su -
```
Run `nano /opt/shibboleth-idp/credentials/secrets.properties` and set the following lines:
```
idp.authn.LDAP.bindDNCredential              = ###IDPUSER_PASSWORD###
idp.attribute.resolver.LDAP.bindDNCredential = %{idp.authn.LDAP.bindDNCredential:undefined}
```
Then, run `nano /opt/shibboleth-idp/conf/ldap.properties` and set the following lines:
```
idp.authn.LDAP.authenticator = bindSearchAuthenticator
idp.authn.LDAP.ldapURL = ldap://ws.shibboleth.lab
idp.authn.LDAP.useStartTLS = false
idp.authn.LDAP.returnAttributes = passwordExpirationTime,loginGraceRemaining
idp.authn.LDAP.baseDN = CN=Users,DC=ws,DC=shibboleth,DC=lab
idp.authn.LDAP.subtreeSearch = false
idp.authn.LDAP.bindDN = CN=idpuser,CN=Users,DC=ws,DC=shibboleth,DC=lab

idp.attribute.resolver.LDAP.ldapURL             = %{idp.authn.LDAP.ldapURL}
idp.attribute.resolver.LDAP.connectTimeout      = %{idp.authn.LDAP.connectTimeout:PT3S}
idp.attribute.resolver.LDAP.responseTimeout     = %{idp.authn.LDAP.responseTimeout:PT3S}
idp.attribute.resolver.LDAP.baseDN              = %{idp.authn.LDAP.baseDN:undefined}
idp.attribute.resolver.LDAP.bindDN              = %{idp.authn.LDAP.bindDN:undefined}

idp.authn.LDAP.userFilter = (sAMAccountName={user})

idp.attribute.resolver.LDAP.useStartTLS         = %{idp.authn.LDAP.useStartTLS:true}
idp.attribute.resolver.LDAP.trustCertificates   = %{idp.authn.LDAP.trustCertificates:undefined}

idp.attribute.resolver.LDAP.searchFilter        = (sAMAccountName=$resolutionContext.principal)

idp.attribute.resolver.LDAP.exportAttributes    = sAMAccountName cn sn givenName mail eduPersonAffiliation
```
```
service jetty restart
```

### Configure persistent NameID
```
sudo su -
```
Run `nano /opt/shibboleth-idp/conf/saml-nameid.properties` and edit the following line:
```
idp.persistentId.sourceAttribute = sAMAccountName
```
Now, run `nano /opt/shibboleth-idp/conf/saml-nameid.xml` and uncomment the following line:
```
<ref bean="shibboleth.SAML2PersistentGenerator" />
```
Finally, run `nano /opt/shibboleth-idp/credentials/secrets.properties` and edit the following line:
```
idp.persistentId.salt = ### result of command 'openssl rand -base64 36' ###
```
```
service jetty restart
```

### Configure Attribute Resolver
```
sudo su -
```
```
wget https://registry.idem.garr.it/idem-conf/shibboleth/IDP5/conf/attribute-resolver-v5-idem-sample.xml -O /opt/shibboleth-idp/conf/attribute-resolver.xml
```
Now, open the file using `nano /opt/shibboleth-idp/conf/attribute-resolver.xml` and remove the following lines:
```
Line 1:  useStartTLS="%{idp.attribute.resolver.LDAP.useStartTLS:true}"
Line 2:  trustFile="%{idp.attribute.resolver.LDAP.trustCertificates}"
```
```
service jetty restart
```

### Configure eduPersonTargetedID
```
sudo su -
```
```
wget https://registry.idem.garr.it/idem-conf/shibboleth/IDP5/conf/attributes/custom/eduPersonTargetedID.properties -O /opt/shibboleth-idp/conf/attributes/custom/eduPersonTargetedID.properties

chown jetty:root /opt/shibboleth-idp/conf/attributes/custom/eduPersonTargetedID.properties

service jetty restart
```