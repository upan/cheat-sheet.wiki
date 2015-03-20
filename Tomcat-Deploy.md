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

### 启动和重启
tomcat启动和关闭的脚本都在 **TOMCAT_HOME\bin\** 下。直接运行脚本即可实现启动和关闭。
~~~
    ./shutdown.sh #关闭当前 实例
    ./startup.sh  #启动当前实例
~~~
