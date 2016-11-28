**对hdfs中文件进行读写，读类似于cat 写类似于cp**
> 1.使用maven构建项目工程，在pom中导入，hadoop-commons，hadoop-client,hadoop-hdfs的依赖

> 2.代码 https://github.com/super-teng/hadoop_base/blob/master/readFile/FileSystemCat.java

> 3.在hadoop中创建一个测试文件，将linux中任意一文件转存至hadoop中，hadoop fs -puts /root/test.txt hdfs://localhost:9000/user/root/test.txt

> 4.将java代码拷贝至linux中，可以使用winscp把代码拷入

> 5.讲java代码放置一个目录下，这个目录要记录下来，之后放到hadoop环境配置文件的classpath中，比如我放的是/opt/hadoop-1.2.1/myclass下
这是就要去hadoop的安装路径中 /conf/hadoop-env.sh打开，在里面的classpath中加入classpath=/opt/hadoop-1.2.1/myclass，这样做的目的是指定了我们hadoop操作的编译路径，要不配置可能出现classnotfound等情况。

> 6.对java代码进行编译，javac -classpath hadoop安装路径下的hadoop-1.2.1.jar java文件。使用jar包对我们的类进行编译

> 7.运行程序，hadoop 主main 需要预定传入的参数



***

> 读取文件代码：https://github.com/super-teng/hadoop_base/blob/master/readFile/FileSystemCat.java

> 指定位置读取代码：https://github.com/super-teng/hadoop_base/blob/master/readFile/FileSystemDoubleCat.java

> 向hdfs中写入代码：https://github.com/super-teng/hadoop_base/blob/master/writeFile/FileCopyWithProgress.java

> 列出指定目录下的路径代码：https://github.com/super-teng/hadoop_base/blob/master/list/ListStatus.java
