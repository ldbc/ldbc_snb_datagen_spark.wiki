## Setup Hadoop
The LDBC data generator uses Apache Hadoop version 2.6.0 and we not guarantee compatibility with newer releases. You can download Hadoop 2.6.0 from [here](http://archive.apache.org/dist/hadoop/core/hadoop-2.6.0/hadoop-2.6.0.tar.gz).

To install Hadoop, untar `hadoop-2.6.0.tar.gz` to your `/home/<user>` folder (we will use `/home/<user>` for this example, but you can choose the folder that best fits your needs):

```console
$ cd /home/<user>
$ wget http://archive.apache.org/dist/hadoop/core/hadoop-2.6.0/hadoop-2.6.0.tar.gz
$ tar xvfz hadoop-2.6.0.tar.gz
```
This will create a directory named `hadoop-2.6.0` in your home folder. Hadoop can be configured to run in three different modes: Standalone, Pseudo-Distributed and Distributed modes. By default, Hadoop is configured to run in Standalone mode, which can only have, at most, one reducer per job and it is intended for debugging purposes. To configure and start up Hadoop in Pseudo-Distributed and Distributed modes, please visit this [page](https://hadoop.apache.org/docs/r2.6.0/hadoop-project-dist/hadoop-common/SingleCluster.html)  and this [page](https://hadoop.apache.org/docs/r2.6.0/hadoop-project-dist/hadoop-common/ClusterSetup.html) respectively.

## Configuring the `run.sh` script

The main configuration is through the file `params.ini` in the `ldbc_snb_datagen`  directory.
You can set multiple options as listed in [Advanced Configuration](https://github.com/ldbc/ldbc_snb_datagen/wiki/Advanced_Configuration).

We provide a [`run.sh`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/run.sh) script to ease the execution of Hadoop. The following variables are used to configure the script:
* `HADOOP_HOME`: points to where Hadoop was installed. Following our example, this folder is `/home/<user>/hadoop-2.6.0`.
* `LDBC_SNB_DATAGEN_HOME`: points to the LDBC data generator folder.
* `PARAM_GENERATION`: indicates whether the parameters for SNB queries are generated. You should only use it with standard scaleFactor (e.g., SF 1). Always disable `PARAM_GENERATION` when using the data generator for non-standard input parameters (e.g., when you set `numYears` instead of using `scaleFactor`).

Example configuration:

```bash
export HADOOP_HOME=/home/<user>/hadoop-2.6.0
# optional configurations
export LDBC_SNB_DATAGEN_HOME=`pwd`
export HADOOP_CLIENT_OPTS="-Xmx2G"
```

Finally, open `/home/<user>/hadoop-2.6.0/etc/hadoop/hadoop-env.sh` and set `JAVA_HOME` to point to your JDK folder.

To make sure the Hadoop job does not run out of memory, increase the heap size (`-Xmx`) to a sufficient value (see the [[Troubleshooting]] page for details).