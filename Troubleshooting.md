The goal of this page is to present frequent issues when executing the generator and their workarounds.

### `java.lang.Throwable` child error

This error arises especially when generating large datasets. Hadoop internally creates several files, threads and its memory footprint is often large. This issue usually appears when the Linux `ulimit` settings are not set appropriately. To solve this problem, try to increase the following system limits:
* stack size
* number of opened files
* number of maximum threads

### `java.lang.OutOfMemoryError`

This error can be cause for both the reasons explained for the error above, but also for not setting the java options correctly. To increase the amount of memory Java can allocate for each childr, go to the `mapred-site.xml` file, which can be found into the `conf` folder of Hadoop, and set the following option to a larger value:

```xml
<property>
  <name>mapred.child.java.opts</name>
  <value>-Xmx4096m</value>
</property>
```

If you are running Hadoop locally, you also can set the `HADOOP_CLIENT_OPTS` environment variable:

```bash
export HADOOP_CLIENT_OPTS="-Xmx4096m"
```

### `java.io.IOException: No space left on device`

Although it may appear that you have enough space in your HDFS system, some operations are performed using your local file system to store temporary files. Be sure that the place Hadoop uses to store these files has enough space available.

In some versions (e.g. 0.2.6), this problem can manifest itself as a generic exception:

```console
TBD
```

To specify a place with ample space, add the following property into `core-site.xml` file:

```xml
<property>
  <name>hadoop.tmp.dir</name>
  <value>/path/to/dir</value>
</property>
```

### Generic Exception

This exception occurs when there is not enough memory avaialable:

```console
null
java.lang.Exception
	at ldbc.snb.datagen.hadoop.HadoopUpdateStreamSorterAndSerializer.run(HadoopUpdateStreamSorterAndSerializer.java:131)
	at ldbc.snb.datagen.generator.LDBCDatagen.runGenerateJob(LDBCDatagen.java:198)
	at ldbc.snb.datagen.generator.LDBCDatagen.main(LDBCDatagen.java:340)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:498)
	at org.apache.hadoop.util.RunJar.run(RunJar.java:221)
	at org.apache.hadoop.util.RunJar.main(RunJar.java:136)
Exception in thread "main" java.lang.Exception
	at ldbc.snb.datagen.hadoop.HadoopUpdateStreamSorterAndSerializer.run(HadoopUpdateStreamSorterAndSerializer.java:131)
	at ldbc.snb.datagen.generator.LDBCDatagen.runGenerateJob(LDBCDatagen.java:198)
	at ldbc.snb.datagen.generator.LDBCDatagen.main(LDBCDatagen.java:340)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:498)
	at org.apache.hadoop.util.RunJar.run(RunJar.java:221)
	at org.apache.hadoop.util.RunJar.main(RunJar.java:136)
```