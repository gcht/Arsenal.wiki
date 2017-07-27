### scp
scp是有Security的文件copy，基于ssh登录。操作起来比较方便，比如要把当前一个文件copy到远程另外一台主机上，可以如下命令。
         
        scp /Users/gct/work/solrhome/yycloudkbcore/conf/data-config.xml root@10.3.13.4:/home/gct/kb_home/yycloudkbcore/conf

    然后会提示你输入另外那台172.19.2.75主机的root用户的登录密码，接着就开始copy了。


常用拷贝：    
    
    scp /Users/gct/softwares/apache-tomcat-8.5.14/webapps/kb/WEB-INF/lib/fastjson-1.2.7.jar  root@10.3.13.4:/home/gct/apache-tomcat-8.5.16/webapps/kb/WEB-INF/lib/
       

如果想反过来操作，把文件从远程主机copy到当前系统，也很简单。
    
        scp -r root@10.3.13.4:/home/gct/kb_home/yycloudkbcore/conf/managed-schema /Users/gct/work/aiserver/
      
  
 ### ps -ef |grep java
 ### kill -9 25447


### scp
scp -r /Users/gct/Downloads/com.yyuap.mkb.jar  root@10.3.13.4:/home/gct/apache-tomcat-8.5.16/webapps/kb/WEB-INF/lib/     
scp -r /Users/gct/Downloads/mkb2  root@10.3.13.4:/home/gct/apache-tomcat-8.5.16/webapps/kb/    
scp -r /Users/gct/Downloads/robot2_web.html  root@10.3.13.4:/home/gct/apache-tomcat-8.5.16/webapps/kb/mkb2/html/app_robot/      
scp -r  /Users/gct/Downloads/web.xml   root@10.3.13.4:/home/gct/apache-tomcat-8.5.16/webapps/kb/WEB-INF/    
scp -r root@10.3.13.4:/home/gct/apache-tomcat-8.5.16/webapps/kb/WEB-INF/web.xml /Users/gct/work/aiserver/       
