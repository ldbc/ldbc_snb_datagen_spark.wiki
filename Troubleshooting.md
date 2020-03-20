## Troubleshooting

The goal of this page is to present frequent issues when executing the generator and their workarounds.

### `java.lang.Throwable` child error

This error arises especially when generating large datasets. Hadoop internally creates several files, threads and its memory footprint is often large. This issue usually appears when the Linux `ulimit` settings are not set appropriately. To solve this problem, try to increase the following system limits:
* stack size
* number of opened files
* number of maximum threads

### `java.lang.OutOfMemoryError`

This error can be cause for both the reasons explained for the error above, but also for not setting the java options correctly. To increase the amount of memory Java can allocate for each child, go to the `mapred-site.xml` file, which can be found into the `conf` folder of Hadoop, and set the following option to a larger value:

```xml
<property>
  <name>mapred.child.java.opts</name>
  <value>-Xmx4G</value>
</property>
```

If you are running Hadoop locally, you also can set the `HADOOP_CLIENT_OPTS` environment variable:

```bash
export HADOOP_CLIENT_OPTS="-Xmx4G"
```

### `java.io.IOException: No space left on device`

Although it may appear that you have enough space in your filesystem for HDFS, some operations are performed (by default) using your temp directory. Be sure that the place Hadoop uses to store these files has enough space available.

An example exception:

```console
java.lang.Exception: org.apache.hadoop.mapreduce.task.reduce.Shuffle$ShuffleError: error in shuffle in OnDiskMerger - Thread to merge on-disk map-outputs
        at org.apache.hadoop.mapred.LocalJobRunner$Job.runTasks(LocalJobRunner.java:462)                                                                                             
        at org.apache.hadoop.mapred.LocalJobRunner$Job.run(LocalJobRunner.java:529)                                                                                        
Caused by: org.apache.hadoop.mapreduce.task.reduce.Shuffle$ShuffleError: error in shuffle in OnDiskMerger - Thread to merge on-disk map-outputs
        at org.apache.hadoop.mapreduce.task.reduce.Shuffle.run(Shuffle.java:134)                                                                                                     
        at org.apache.hadoop.mapred.ReduceTask.run(ReduceTask.java:376)                                                                                                    
        at org.apache.hadoop.mapred.LocalJobRunner$Job$ReduceTaskRunnable.run(LocalJobRunner.java:319)                          
        at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)                                                                                                   
        at java.util.concurrent.FutureTask.run(FutureTask.java:266)                                                                                                        
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)                                      
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)                                                                                           
        at java.lang.Thread.run(Thread.java:748)                                                                                                                                           
Caused by: org.apache.hadoop.fs.FSError: java.io.IOException: No space left on device                                                                                      
        at org.apache.hadoop.fs.RawLocalFileSystem$LocalFSFileOutputStream.write(RawLocalFileSystem.java:226)                   
        at java.io.BufferedOutputStream.write(BufferedOutputStream.java:122)                                                                                                         
        at org.apache.hadoop.fs.FSDataOutputStream$PositionCache.write(FSDataOutputStream.java:58)                                                                         
        at java.io.DataOutputStream.write(DataOutputStream.java:107)                                                            
        at org.apache.hadoop.mapred.IFileOutputStream.write(IFileOutputStream.java:88)                                                                                               
        at org.apache.hadoop.fs.FSDataOutputStream$PositionCache.write(FSDataOutputStream.java:58)                                                                         
        at java.io.DataOutputStream.write(DataOutputStream.java:107)                                                            
        at org.apache.hadoop.mapred.IFile$Writer.append(IFile.java:245)                                                                                                              
        at org.apache.hadoop.mapred.Merger.writeFile(Merger.java:210)                                                                                                      
        at org.apache.hadoop.mapreduce.task.reduce.MergeManagerImpl$OnDiskMerger.merge(MergeManagerImpl.java:564)               
        at org.apache.hadoop.mapreduce.task.reduce.MergeThread.run(MergeThread.java:94)                                                                                               
Caused by: java.io.IOException: No space left on device                                                                                                                
        at java.io.FileOutputStream.writeBytes(Native Method)                                                                                                         
        at java.io.FileOutputStream.write(FileOutputStream.java:326)                          
        at org.apache.hadoop.fs.RawLocalFileSystem$LocalFSFileOutputStream.write(RawLocalFileSystem.java:224)
        ... 10 more
```

In older versions (e.g. 0.2.6), this problem can manifest itself as a generic exception:

```console
java.lang.Exception: org.apache.hadoop.util.DiskChecker$DiskErrorException: Could not find any valid local directory for output/spill0.out
        at org.apache.hadoop.mapred.LocalJobRunner$Job.runTasks(LocalJobRunner.java:462)
        at org.apache.hadoop.mapred.LocalJobRunner$Job.run(LocalJobRunner.java:522)
Caused by: org.apache.hadoop.util.DiskChecker$DiskErrorException: Could not find any valid local directory for output/spill0.out
        at org.apache.hadoop.fs.LocalDirAllocator$AllocatorPerContext.getLocalPathForWrite(LocalDirAllocator.java:402)
        at org.apache.hadoop.fs.LocalDirAllocator.getLocalPathForWrite(LocalDirAllocator.java:150)
        at org.apache.hadoop.fs.LocalDirAllocator.getLocalPathForWrite(LocalDirAllocator.java:131)
        at org.apache.hadoop.mapred.MROutputFiles.getSpillFileForWrite(MROutputFiles.java:146)
        at org.apache.hadoop.mapred.MapTask$MapOutputBuffer.sortAndSpill(MapTask.java:1584)
        at org.apache.hadoop.mapred.MapTask$MapOutputBuffer.flush(MapTask.java:1482)
        at org.apache.hadoop.mapred.MapTask$NewOutputCollector.close(MapTask.java:720)
        at org.apache.hadoop.mapred.MapTask.runNewMapper(MapTask.java:790)
        at org.apache.hadoop.mapred.MapTask.run(MapTask.java:341)
        at org.apache.hadoop.mapred.LocalJobRunner$Job$MapTaskRunnable.run(LocalJobRunner.java:243)
        at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
        at java.util.concurrent.FutureTask.run(FutureTask.java:266)
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
        at java.lang.Thread.run(Thread.java:748)
[...]
Error during execution                                                                               
null                                                                     
java.lang.Exception                                                   
        at ldbc.snb.datagen.hadoop.HadoopMergeFriendshipFiles.run(HadoopMergeFriendshipFiles.java:117)                                    
        at ldbc.snb.datagen.generator.LDBCDatagen.runGenerateJob(LDBCDatagen.java:153)  
        at ldbc.snb.datagen.generator.LDBCDatagen.main(LDBCDatagen.java:372)       
        at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)                                                          
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)                              
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)  
        at java.lang.reflect.Method.invoke(Method.java:498)                                       
        at org.apache.hadoop.util.RunJar.run(RunJar.java:221)                                 
        at org.apache.hadoop.util.RunJar.main(RunJar.java:136)
```

**Solution:** To specify a location with ample space, set the value of `hadoop.tmp.dir` by adding the following property into `core-site.xml` file:

```xml
<property>
  <name>hadoop.tmp.dir</name>
  <value>/path/to/dir</value>
</property>
```

### Generic Exception

This exception occurs when there is not enough memory available:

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
