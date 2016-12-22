> ###概念：
  
>    pig是一个探索大规模数据集的脚本语言，原有的操作是通过使用mapreduce程序来进行调控，但是书写mapreduce程序过于繁琐，于是乎产生了pig这个脚本语言，他通过在几条简单的命令来实现mapreduce的工作。

> ### 语言：
   
> 由于使用的是脚本语言，它的名称叫做 pig latin。是一种处理数据流的语言，这个语言会在内部翻译为mapreduce程序，但是这个过程对编程人员是透明的。所以我们的工作就很简单了，单纯关注语法逻辑，大大简化了开发的难度。

> ###安装：
   
> 从官网上下载完相应版本的pig压缩包之后（版本和hadoop版本需要进行对应），进行解压，之后设置好环境变量使得我们可以在任何路径下都可以执行pig命令即可。

> ###运行模式：
   
>运行模式分为本地模式和mapreduce模式， pig -x local 进入本地模式，本地模式不会涉及到分布式的处理, pig -x mapreduce 进入mapreduce模式，这样的话就会涉及到分布式的操作，即使是伪分布式的也可以进行使用。但是一定要保证机器上已经正确设置了hadoop的各部分参数。

> ###Grunt:
  
> 是一种运行pig命令的交互式外壳环境，类似于shell,他对我们的命令进行解析翻译成mapreduce程序进行执行，我们可以在这个模式中进行程序的运行。

> ###运行方式：
 
>  第一种就是可以在grunt中通过输入逐行pig latin的方式来运行我们的程序。第二种是使用脚本来进行运行，先把 pig latin 语句写到一个文件中，通过 pig xxx 文件进行运行脚本。第三种就是在java程序中进行运行，把pig latin语言嵌入到我们的Java程序中，类似于JDBC。

> ###例子：

>我们使用grunt命令行的方式进行运行，因为这样可以方便我们的阅读，通过pig 书写一个wordcount的例子。

>1. 创建一个例子文件 wordcount.txt  vim wordcount.txt 里面的内容  my name is yt i am a good boy this is me yt good boy 

>2. 将其存储到hdfs之上。hadoop fs -put wordcount.txt /user/

>3. 进入grunt交互中 pig (后面什么都不加他会自动检测当前环境中配没配置mapreduce环境如果配置了则进行mapreduce环境反之则进行本地模式)

>4. data =LOAD '/user/wordcount.txt' AS (line chararray); //加载这个数据使用的类型是数组类型存储到data关系中去。

>5. words =FOREACH data GENERATE FLATTEN(TOKENIZE(line)) as word; //轮询data关系，将其中line类型去除掉分隔符取别名为word存入新    关系words中去，这样就拆分成了一个一个的单词存放到了word中去了

>6. grp =GROUP words by word; //对这些数据进行分组吧相同的单词放到一组中去

>7. result =FOREACH grp GENERATE group,COUNT(words);//将分组的数据输出一个分组名也就是word以及当前组中所有单词个数，使用了count函数，这里的words并不是全部的数据，而是当前组中的全部数据。相当于sql语句中计算全部数值但是前提条件是group组中的。group代表之前word分组标示。
>8. dump result; //将程序运行结果打印到屏幕上。
 
> ###pig与sql及hive的区别：

>看完例子之后我们会发现pig语句的书写和sql语句以及hive语句特别相似，这其中的区别又是什么呢？

>1. 首先和sql语言的区别在于，我们的pig是一个脚本语言，他只是针对特定的某一个数据场景进行的处理，二sql语句是一种通用性的语句，他可以针对于所有通用的场景，这其中的原因在于我们的sql语句操作的是我们的数据库中的数据所有数据具有统一性的特征，而pig操作的是我们不规则文本中的数据，这样的话我们的操作就需要针对特定的场景进行处理了。

>2. 而与hive的区别在于，hive需要所有数据存储在表中，这里的表是hive的表，而这种表又右hive来进行同一管理和操作，而pig则不需要将数据存储在表中，操作时候进行读取即可，因为二者所应用的场景不同，我们hive是要做出数据分析的仓库，所以需要对数据进行组织存储，而我们的pig是用来代替mapreduce程序的，并不需要对数据进行规格化存储。

> ###pig程序运行特点：

> pig的程序在不遇到dump或者store这类执行语句的时候，都只是解析当前语句，判断当前语句是否有错误，如果有错误则提示错误，如果没有错误则继续向下解析，当遇到执行语句时开始进行执行上面全部解析的语句，这样的话解析的过程速度不会受到影响。

> ###多查询执行：

> 当有多条执行语句的时候比如store语句，我们对程序就只解析一次而进行两次执行，也就是第二次相同的执行语句我们不会再次解析我们的语句了。

> ###关键字及函数：

>pig latin 语句中包含许多关键字及函数，比如load foreach generate group join count()可以进行自己查阅，很简单和sql很类似，需要提出的一点是我们这里面包含了join和cross关键字也就是我们的pig latin语句可以处理我们mp程序无法处理的连接操作。

> ###UDF:

>UDF也就是用户自定义函数，这个函数是我们pig的一大亮点，它支持我们的用户来进行自己书写程序来定制自己的函数进行操作，这样使我们的pig程序充满了无尽的想象力。可以根据自己相应的需求去继承相应操作的类进行重写方法来实现。

> ###自定义函数将小写单词全部变成大写：


      
      package com.baiduwaimai.pig;
      import org.apache.pig.EvalFunc;
      import org.apache.pig.data.Tuple;
      import java.io.IOException;

     /**
       * Created by Super腾 on 2016/12/21.
     */
     public class Up extends EvalFunc<String>{
        public String exec(Tuple tuple) throws IOException {
            //健壮性判断，没有输入数据时
            if(tuple == null || tuple.size() == 0){
                return null;
            }
            try{
                //将所有小写转化为大写
                String s = (String)tuple.get(0);
                return s.toUpperCase();
            }catch(IOException e){
                throw e;
            }
        }
     }



> 程序很简单，就是集成evalfunc<String>这个类，就是操作函数类注意这个泛型是一定要加的，要不然在程序运行的时候就会出现，传入参数为空无法进行初始化的错误，应该是1045。里面的truple参数是一个代表传入参数的包装类，底层包装的就是arraylist。处理完将数据返回即可。

>###执行UDF：

>1. 程序编码，我们上边已经搞定了。

>2. 对代码进行打包。我们使用的是idea，选择file-> project structure 在对话框中选择+号->empty project->起名选路径把需要的依赖添加进来（就是把右边的东西选择add output中）

>3. 将jar包上传到linux中，使用winscp。

>4. 将jar包上传到hdfs中。hadoop fs -put xx.jar /user/

>5. 进行执行


    
      REGISTER xx.jar; //注册刚才的某jar包
      data =LOAD '/user/xxxx.txt' AS (line chararray);  //加载数据
      newData =Filter data BY com.baidu.pig.Up(data); //注意这里使用类的时候一定要指定该类的全限定名称。将待处理子串传进去
      illustrate newData;//阐述一下这个关系的执行计划。



> 我们会发现文本中的小写单词变成大写的了。


> ###常用技巧：

> 我们可以自己进行mapreduce程序个数的设定 pig.exec.reducers.bytes.per.reducer来进行增加或减少个数。

> 我们可以在pig latin 中使用 $xx某参数，之后在开始时候声明这个xx参数，把这个参数指定为某一个路径中的文件，然后在文件中修改字段达到修改这个参数的效果，类似于将数据写到xml中，编译维护和调控。


***
 
>## _END_

***