## Apache Tomcat 8 Configuration

### connectionTimeout 変更方法
```
$ sudo vim /etc/tomcat8/server.xml
```
```
<Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="600000"
               redirectPort="8443" />
```
600000のところを任意の値にする。msなのでこの場合は10分

### heap 変更方法
```
$ sudo vim /etc/tomcat8/tomcat8.conf
```
```
JAVA_OPTS="-Xmx2048m -Xms256m"
```
