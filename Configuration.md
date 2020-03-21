## Setup Hadoop

The LDBC data generator uses [Apache Hadoop 3.2.1](http://archive.apache.org/dist/hadoop/core/hadoop-3.2.1/hadoop-3.2.1.tar.gz).

To install Hadoop, untar `hadoop-3.2.1.tar.gz` to your home folder `~` (we will use the home for this example, but you can choose the folder that best fits your needs):

```bash
cd ~
wget http://archive.apache.org/dist/hadoop/core/hadoop-3.2.1/hadoop-3.2.1.tar.gz
tar xf hadoop-3.2.1.tar.gz
```

This will create a directory named `hadoop-3.2.1` in your home folder. Hadoop can be configured to run in three different modes: Standalone, Pseudo-Distributed and Distributed modes. By default, Hadoop is configured to run in Standalone mode, which can only have, at most, one reducer per job and it is intended for debugging purposes. To configure and start Hadoop in Pseudo-Distributed and Distributed modes, please visit the [Single Node Cluster](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-common/SingleCluster.html) and the [Cluster Setup](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-common/ClusterSetup.html) pages, respectively.

### Pseudo-distributed Hadoop
If you need a pseudo-distributed setup (which allows using multiple threads) and would rather skip tinkering with Hadoop settings, we have compiled these short instructions to help you out:

1. Make sure `ssh localhost` works, by following [these instructions](https://hadoop.apache.org/docs/r3.2.1/hadoop-project-dist/hadoop-common/SingleCluster.html#Setup_passphraseless_ssh).

1. Make sure the environment variables are correctly set.

    ```bash
    export HADOOP_HOME=/your/hadoop/path
    export JAVA_HOME=/your/jdk/home
    ```

1. Set the Hadoop XML configuration files in `$HADOOP_HOME`. Make sure you set directories such as `{/your/hadoop/home}` and `{/your/hadoop/data/dir}` correctly.

    * `core-site.xml`

        ```xml
        <?xml version="1.0"?>
        <configuration>
          <property>
            <name>fs.defaultFS</name>
            <value>hdfs://localhost:9000/</value>
          </property>
          <property>
            <name>hadoop.tmp.dir</name>
            <value>/tmp</value>
          </property>
        </configuration>
        ```

    * `hdfs-site.xml`

        ```xml
        <configuration>
          <property>
            <name>dfs.replication</name>
            <value>1</value>
          </property>
          <property>
            <name>dfs.name.dir</name>
            <value>file:///{your/hadoop/data/dir}/hdfs/namenode</value>
          </property>
          <property>
            <name>dfs.data.dir</name>
            <value>file:///{your/hadoop/data/dir}/hdfs/datanode</value>
          </property>
        </configuration>
        ```
    
    * `mapred-site.xml`

        ```xml
        <?xml version="1.0"?>
        <configuration>
          <property>
            <name>mapreduce.framework.name</name>
            <value>yarn</value>
          </property>
          <property>
            <name>mapreduce.jobtracker.address</name>
            <value>yarn</value>
          </property>

          <property>
            <name>yarn.app.mapreduce.am.env</name>
            <value>HADOOP_MAPRED_HOME={/your/hadoop/home}</value>
          </property>
          <property>
            <name>mapreduce.map.env</name>
            <value>HADOOP_MAPRED_HOME={/your/hadoop/home}</value>
          </property>
          <property>
            <name>mapreduce.reduce.env</name>
            <value>HADOOP_MAPRED_HOME={/your/hadoop/home}</value>
          </property>

          <property>
            <name>mapreduce.job.running.map.limit</name>
            <value>8</value>
          </property>
          <property>
            <name>mapreduce.job.running.reduce.limit</name>
            <value>8</value>
          </property>
          <property>
            <name>mapreduce.tasktracker.map.tasks.maximum</name>
            <value>2</value>
          </property>
          <property>
            <name>mapreduce.tasktracker.reduce.tasks.maximum</name>
            <value>2</value>
          </property>

          <!-- these settings may or may not be useful -->
          <!--
          <property>
            <name>mapreduce.task.timeout</name>
            <value>600000000</value>
          </property>
          -->
          <!--
          <property>
            <name>mapreduce.job.counters.limit</name>
            <value>20000</value>
            <description>Limit on the number of counters allowed per job. The default value is 200.</description>
          </property>
          -->
        </configuration>
        ```

    * `yarn-site.xml`

        ```xml
        <?xml version="1.0"?>
        <configuration>
          <property>
            <name>yarn.nodemanager.aux-services</name>
            <value>mapreduce_shuffle</value>
          </property>
          <property>
            <name>yarn.nodemanager.aux-services.mapreduce_shuffle.class</name>
            <value>org.apache.hadoop.mapred.ShuffleHandler</value>
          </property>

          <!-- for 20GBs of RAM -->
          <property>
            <name>yarn.nodemanager.resource.memory-mb</name>
            <value>20000</value>
          </property>
          <property>
            <name>yarn.scheduler.minimum-allocation-mb</name>
            <value>512</value>
          </property>
          <property>
            <name>yarn.scheduler.maximum-allocation-mb</name>
            <value>4096</value>
          </property>

          <property>
            <name>yarn.resourcemanager.hostname</name>
            <value>localhost</value>
          </property>
          <property>
            <name>yarn.nodemanager.local-dirs</name>
            <value>{/your/hadoop/data/dir/}yarn/nodemanager/data</value>
          </property>
          <property>
            <name>yarn.nodemanager.log-dirs</name>
            <value>{/your/hadoop/data/dir/}yarn/nodemanager/log</value>
          </property>
        </configuration>
        ```

1. Initialize Hadoop with the following commands. In case you get any errors, visit the [[Troubleshooting]] page.

    ```bash
    export MY_HADOOP_DATA_DIR=/your/hadoop/data/dir

    alias hrestart="cd $HADOOP_HOME && \
        echo '>> Stop YARN'     && sbin/stop-yarn.sh && \
        echo '>> Stop HDFS'     && sbin/stop-dfs.sh && \
        echo '>> Cleanup'       && rm -rf $HADOOP_HOME/logs/* && rm -rf /tmp/hadoop-* && rm -rf ~/hadoopdata && rm -rf $MY_HADOOP_DATA_DIR && \
        echo '>> Init dirs'     && mkdir -p $MY_HADOOP_DATA_DIR/hdfs/{namenode,datanode} $MY_HADOOP_DATA_DIR/yarn/nodemanager/{data,log} && \
        echo '>> Format HDFS'   && bin/hadoop namenode -format \
        echo '>> Start HDFS'    && sbin/start-dfs.sh && \
        echo '>> Init HDFS'     && bin/hdfs dfs -mkdir -p /user/$USER/ && \
        echo '>> Start YARN'    && sbin/start-yarn.sh && \
        echo '>> Initialized'   && \
        echo 'hrestart succesful'"

    alias htest="cd $HADOOP_HOME && \
        bin/hdfs dfs -mkdir -p /user/$USER && \
        bin/hdfs dfs -mkdir input && \
        bin/hdfs dfs -put etc/hadoop/*.xml input &&
        echo 'htest successful'"
    ```

1. Restart & test Hadoop with `hrestart && htest`.

1. Fine-tune the logger. We found that setting log levels in `mapred-conf.xml` does not yield the expected result but there are two ways that work.

    * Use an environment variable:

    ```bash
    # reduce clutter in the Hadoop output
    export HADOOP_LOGLEVEL=WARN
    ```

    * Overwrite the `$HADOOP_HOME/etc/hadoop/log4j.properties` file with the  `src/main/resources/log4j.properties` file.

1. Set the number of threads. For example, to get 8 threads, run:

    ```bash
    echo "ldbc.snb.datagen.generator.numThreads:8" >> params.ini
    ```

## Configuring the `run.sh` script

The main configuration is through the file `params.ini` in the `ldbc_snb_datagen`  directory.
You can set multiple options as listed in [Advanced Configuration](https://github.com/ldbc/ldbc_snb_datagen/wiki/Advanced_Configuration).

We provide a [`run.sh`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/run.sh) script to ease the execution of Hadoop. The following variables are used to configure the script:
* `HADOOP_HOME`: points to where Hadoop was installed. Following our example, this folder is `~/hadoop-3.2.1`.
* `LDBC_SNB_DATAGEN_HOME`: points to the LDBC data generator folder.
* ~`PARAM_GENERATION` [deprecated]: whether the parameters for SNB queries are generated. You should only use it with standard scaleFactor (e.g., SF 1). Always disable `PARAM_GENERATION` when using the data generator for non-standard input parameters (e.g., when you set `numYears` instead of using `scaleFactor`).~

Example configuration (you might want to save these in the `.bashrc` file):

```bash
export HADOOP_HOME=~/hadoop-3.2.1
# optional configurations
export LDBC_SNB_DATAGEN_HOME=`pwd` # set to the ldbc_snb_datagen repo's location
export HADOOP_CLIENT_OPTS="-Xmx2G" # increase for sizes above SF1
```

Finally, open `~/hadoop-3.2.1/etc/hadoop/hadoop-env.sh` and set `JAVA_HOME` to point to your JDK folder.

To make sure the Hadoop job does not run out of memory, increase the heap size (`-Xmx`) to a sufficient value (see the [[Troubleshooting]] page for details).

## Parameter generation

If you'd like to skip parameter generation, add the following line in the Datagen configuration (`params.ini`):

```console
ldbc.snb.datagen.parametergenerator.parameters:false
```

## Generator parameters

The LDBC data generator is configured by means of the [`params.ini`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/params.ini) file, which is found at the LDBC data generator root folder. Set the parameters properly to meet your needs. There are two ways to configure the size of the desired data output: by setting the scale factor or by setting the number of persons, starting year and the number of years the data generated span. The `params.ini` file contains the following options:

* `ldbc.snb.datagen.generator.numPersons`
    * default: `10000`
    * description: The number of persons to generate
* `ldbc.snb.datagen.generator.numYears`
    * default: `3`
    * description: The amount of years of activity
* `ldbc.snb.datagen.generator.startYear`
    * default: `2010`
    * description: The start year of simulation.
* `ldbc.snb.datagen.serializer.personSerializer`
    * description: The class to serialize the persons and knows relationships of the network
    * other options:
        * [`ldbc.snb.datagen.serializer.snb.interactive.CSVPersonSerializer`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/src/main/java/ldbc/snb/datagen/serializer/snb/interactive/CSVPersonSerializer.java) (default)
        * [`ldbc.snb.datagen.serializer.snb.interactive.CSVMergeForeignPersonSerializer`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/src/main/java/ldbc/snb/datagen/serializer/snb/interactive/CSVMergeForeignPersonSerializer.java)
        * [`ldbc.snb.datagen.serializer.snb.interactive.TurtlePersonSerializer`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/src/main/java/ldbc/snb/datagen/serializer/snb/interactive/TurtlePersonSerializer.java)
* `ldbc.snb.datagen.serializer.invariantSerializer`
    * description: The class to serialize the persons and knows relationships of the network
    * options:
        * [`ldbc.snb.datagen.serializer.snb.interactive.CSVInvariantSerializer`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/src/main/java/ldbc/snb/datagen/serializer/snb/interactive/CSVInvariantSerializer.java) (default)
        * [`ldbc.snb.datagen.serializer.snb.interactive.CSVMergeForeignInvariantSerializer`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/src/main/java/ldbc/snb/datagen/serializer/snb/interactive/CSVMergeForeignInvariantSerializer.java)
        * [`ldbc.snb.datagen.serializer.snb.interactive.TurtleInvariantSerializer`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/src/main/java/ldbc/snb/datagen/serializer/snb/interactive/TurtleInvariantSerializer.java)
* `ldbc.snb.datagen.serializer.personActivitySerializer`
    * description: The class to serialize the persons and knows relationships of the network
    * options:
      * [`ldbc.snb.datagen.serializer.snb.interactive.CSVPersonActivitySerializer`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/src/main/java/ldbc/snb/datagen/serializer/snb/interactive/CSVPersonActivitySerializer.java) (default)
      * [`ldbc.snb.datagen.serializer.snb.interactive.CSVMergeForeignPersonActivitySerializer`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/src/main/java/ldbc/snb/datagen/serializer/snb/interactive/CSVMergeForeignPersonActivitySerializer.java)
      * [`ldbc.snb.datagen.serializer.snb.interactive.TurtlePersonActivitySerializer`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/src/main/java/ldbc/snb/datagen/serializer/snb/interactive/TurtlePersonActivitySerializer.java)
* `ldbc.snb.datagen.serializer.compressed`
    * default: `false`
    * description: Specifies to compress the output data in gzip.
* `ldbc.snb.datagen.serializer.outputDir`
    * default: `./`
    * description: Specifies the folder to output the data.
* `ldbc.snb.datagen.serializer.updateStreams`
    * default: `false`
    * description: Specifies to generate the update streams of the network. If set to false, then the update portion of the network is output as static
* `ldbc.snb.datagen.serializer.activity`
    * default: `true`
    * description: Specifies to generate a person's activity. Its value is `true` by default and for the SNB scale factors, and `false` for the Graphalytics scale factors.
* `ldbc.snb.datagen.generator.numThreads`
    * default: `1`
    * description: Sets the number of threads to use. Only works for pseudo-distributed mode, see Section ["Setup Hadoop"](#setup-hadoop).

Besides these parameters, Datagen supports predefined configurations (`numPersons`, `startYear`, `numYears`, `degreeDistribution`, etc.), named scale factors, which serve to generate data at different scales for specific benchmarks such as the LDBC SNB or Graphalytics. The semantics of scale factors depend on the benchmark they belong to. Currently, the following scale factors are defined:

* `snb.interactive.0.1`
* `snb.interactive.0.3`
* `snb.interactive.1`
* `snb.interactive.3`
* `snb.interactive.10`
* `snb.interactive.30`
* `snb.interactive.100`
* `snb.interactive.300`
* `snb.interactive.1000`
* `graphalytics.1`
* `graphalytics.3`
* `graphalytics.10`
* `graphalytics.30`
* `graphalytics.100`
* `graphalytics.300`
* `graphalytics.1000`
* `graphalytics.3000`
* `graphalytics.10000`
* `graphalytics.30000`

These scale factors are set by means of option `ldbc.snb.datagen.generator.scaleFactor`. Scale factors are loaded at the beginning of params.ini parsing. Comment with "#" other options affecting the amount of data generated not to conflict with them. If both the scale factor and the number of persons, start year or number of years are set, the latter will have a higher priority.

An example of a configuration file (by number of persons, start year and number of years):

```console
ldbc.snb.datagen.generator.numPersons:100000
ldbc.snb.datagen.generator.numYears:3
ldbc.snb.datagen.generator.startYear:2010

ldbc.snb.datagen.serializer.personSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonSerializer
ldbc.snb.datagen.serializer.invariantSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVInvariantSerializer
ldbc.snb.datagen.serializer.personActivitySerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonActivitySerializer

ldbc.snb.datagen.generator.numThreads:1
```

### SNB workloads

For the LDBC SNB Interactive and BI workloads, Datagen uses the same configuration parameters and classes (`snb.interactive.*` for scale factors and `ldbc.snb.datagen.serializer.snb.interactive.*` for serializers).
