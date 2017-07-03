## Summary About EasyML Install Common Problems##

### （1）Install Enviromment

- **Issues 1: Can't visit http://hadoop-master:11000/oozie/ and prompt IO_ERROR: java.net.ConnectException: Connection refused**

> After finish install oozie, you can't visit http://hadoop-master:11000/oozie/ and when you execute oozie status check by below command in hadoop-master container, it appear connection exception:
> 
>      oozie admin -oozie http://hadoop-master:11000/oozie -status
>      //Meet below exception
>      Error: IO_ERROR:java.net.ConnectException: Connection refused
  then you can try to restart oozie again in hadoop-master container like belows:

>     rm -rf $OOZIE_HOME/logs/*    //Clear log directory
>     rm -rf $OOZIE_HOME/oozie-server/logs/*    //Clear log directory
>     rm -rf $OOZIE_HOME/oozie-server/temp/*    //Clear temp directory
>     rm -rf $OOZIE_HOME/oozie-server/webapps/oozie/     //Delete oozie 
>     rm -rf $OOZIE_HOME/oozie-server/webapps/oozie.war    //Delete oozie.war
>     ./root/start-oozie.sh    //Rerun the start script about oozie

- **Issues 2: Can't login the EasyML system, when visit http://hadoop-master:18080/EMLStudio**
> After finish all the steps in QuickStart, you visit http://hadoop-master:18080/EMLStudio and can't login the system.
> 
> (1) Firstly, you should check mysql container is working, especially you install the docker in windows. Because the system memory will influence the container start process. And also you should check your account and password.
> 
> (2) If(1) is ok, you can visit [google drive disk](https://drive.google.com/open?id=0B5Lj6qkCMBbFWW5uYlJwb2drb1k) or [Baidu Cloud](https://pan.baidu.com/s/1jH6SToy) to download the latest EMLStudio.war(located in
`/cluster/config/EMLStudio.war`)，and copy to hadoop-master container tomcat webapps directory.

>     docker cp your_dir/EMLStudio.war hadoop-master:/usr/local/tomcat/webapps/    //Copy file from your own entity machine to docker continer
> **Additional:** Above problem is happend by the xml-api.jar version conflicted, in the tomcat log, when you login the system ,you will find the below exception

<img src="http://orwensdqy.bkt.clouddn.com/bug_login_error.png" width = "100%" alt="Origin_images"/>

in the pom.xml the dom4j and oozie-client have the different version about xml-api.jar, which we need xml-api-1.4.01 in oozie-client.
<img src="http://orwensdqy.bkt.clouddn.com/bug_xml_version.png" width = "90%" alt="Origin_images"/>

So we need to exclude the dom4j xml-apis(We have update this in our project).
>            <dependency>
>    			<groupId>dom4j</groupId>
>    			<artifactId>dom4j</artifactId>
>    			<version>1.6.1</version>
>    			<exclusions>
>    				<exclusion>
>    					<artifactId>xml-apis</artifactId>
>    					<groupId>xml-apis</groupId>
>    				</exclusion>
>    			</exclusions>
>         	</dependency>
    
### （2）Developer Environment