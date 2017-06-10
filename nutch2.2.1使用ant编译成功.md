 2.2 编译时间过长

    nutch使用ivy进行构建，故编译时间长，还可能由于需要fq导致一些依赖无法下载，导致build failed。解决办法：      
    修改该文件：ivy/ivysettings.xml        
     http://mirrors.ibiblio.org/maven2/     
     替换     
     http://repo1.maven.org/maven2/        