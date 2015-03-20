## 使用Tomcat部署 Java项目，war包

### 使用maven打war包

在pom文件目录下：
~~~
   mvn package
~~~

### 部署war包
在TOMCAT_HOME\conf\server.xml中，找到如这句话：
~~~
<Host name="localhost" appBase="webapps"
unpackWARs="true" autoDeploy="true"
xmlValidation="false" xmlNamespaceAware="false">
~~~
### 修改Tomcat端口号

### 启动和重启