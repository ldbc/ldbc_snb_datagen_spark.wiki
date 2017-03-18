The goal of this page is to present frequent issues when executing the generator and their workarounds.

**java.lang.throwable child error**

This error arises specially when generating large datasets. Hadoop internally creates several files, threads and its memory footprint is often large. This issue usually appears when the linux ulimit settings are not set appropriately. To solve this problem, try to increase the following system limits:
* stack size
* number of opened files
* number of maximum threads


**java.lang.OutOfMemoryError**

This error can be cause for both the reasons explained for the error above, but also for not setting the java options correctly. To increase the amount of memory java can allocate for each children, go to the `mapred-site.xml` file, which can be found into the `conf` folder of Hadoop, and set the following option to a larger value:

```
 <property>
     <name>mapred.child.java.opts</name>
    <value>-Xmx4096m</value>
 </property>
```

If you are running Hadoop locally, you also can set the `HADOOP_CLIENT_OPTS` environment variable:

```bash
export HADOOP_CLIENT_OPTS="-Xmx8G"
```

**java.io.IOException: No space left on device**

Although it may appear that you have enough space in your HDFS system, some operations are performed using your local file system to store temporary files. Be sure that the place hadoop uses to store these files has enough space available. To specify such place, add the following property into `core-site.xml` file:

```
  <property>
      <name>hadoop.tmp.dir</name>
      <value>/path/to/dir</value>
  </property>
```
