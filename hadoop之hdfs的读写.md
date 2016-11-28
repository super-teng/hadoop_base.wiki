**读取hdfs中文件内容，类似一个cat操作**
> 1.使用maven构建项目工程，在pom中导入，hadoop-commons，hadoop-client,hadoop-hdfs的依赖

> 2.写代码

`		IOUtils.copyBytes(in, System.out, 4096, false);
		} finally {
			IOUtils.closeStream(in);
		}	
	}`
3.
