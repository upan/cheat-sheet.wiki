## 使用Tomcat部署 Java项目，war包

本文主要是记录如何在tomcat下部署war包以及如何通过配置去除端口和项目名。

### 使用maven打war包

在pom文件目录下：
~~~
   mvn package
~~~

### 将war包部署为子项目(即通过项目名称来访问)

### 部署war包为独立项目
在**TOMCAT_HOME\conf\server.xml**中，找到如这句话：
~~~
<Host name="localhost" appBase="webapps"
unpackWARs="true" autoDeploy="true"
xmlValidation="false" xmlNamespaceAware="false">
~~~
### 修改Tomcat端口号
在TOMCAT_HOME\conf\server.xml中，找到如这句话：
~~~
 <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
~~~
Tomcat默认端口为8080,将8080端口修改为80即可不用通过端口访问，修改如下：
~~~
 <Connector port="80" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
~~~

### 启动和重启Tomcat实例
Tomcat启动和关闭的脚本都在 **TOMCAT_HOME\bin\** 下。直接运行脚本即可实现启动和关闭。
~~~
    ./shutdown.sh #关闭当前 实例
    ./startup.sh  #启动当前实例
~~~
