#Configuration

##Setup Hadoop
The LDBC data generator uses Apache Hadoop version 2.6.0 and we not guarantee compatibility with newer releases. You can download Hadoop 2.6.0 from [here](http://archive.apache.org/dist/hadoop/core/hadoop-2.6.0/hadoop-2.6.0.tar.gz).

To install Hadoop, untar `hadoop-2.6.0.tar.gz` to your `/home/user` folder (we will use `/home/user` for this example, but you can choose the folder that best fits your needs):
```
cd /home/user
$ tar xvfz hadoop-2.6.0.tar.gz
```
This will create a directory named `hadoop-2.6.0` in your home folder. Hadoop can be configured to run in three different modes: Standalone, Pseudo-Distributed and Distributed modes. By default, Hadoop is configured to run in Standalone mode, which can only have, at most, one reducer per job and it is intended for debugging purposes. To configure and start up Hadoop in Pseudo-Distributed and Distributed modes, please visit this [page](https://hadoop.apache.org/docs/r2.6.0/hadoop-project-dist/hadoop-common/SingleCluster.html)  and this [page](https://hadoop.apache.org/docs/r2.6.0/hadoop-project-dist/hadoop-common/ClusterSetup.html) respectively.

## Configuring the run.sh script ##

We provide a `run.sh` script to ease the execution of Hadoop. This script looks like this:

```
 #!/bin/bash
#!/bin/bash
DEFAULT_HADOOP_HOME=/home/user/hadoop-2.6.0 #change to your Hadoop folder
DEFAULT_LDBC_SNB_DATAGEN_HOME=/home/user/ldbc_snb_datagen #change to your ldbc_snb_datagen folder
PARAM_GENERATION=1 #param generation

# allow overriding configuration from outside via environment variables
# i.e. you can do
#     HADOOP_HOME=/foo/bar LDBC_SNB_DATAGEN_HOME=/baz/quux ./run.sh
# instead of changing the contents of this file
HADOOP_HOME=${HADOOP_HOME:-$DEFAULT_HADOOP_HOME}
LDBC_SNB_DATAGEN_HOME=${LDBC_SNB_DATAGEN_HOME:-$DEFAULT_LDBC_SNB_DATAGEN_HOME}

export HADOOP_HOME
export LDBC_SNB_DATAGEN_HOME

mvn clean
mvn assembly:assembly

cp $LDBC_SNB_DATAGEN_HOME/target/ldbc_snb_datagen.jar $LDBC_SNB_DATAGEN_HOME/
rm $LDBC_SNB_DATAGEN_HOME/target/ldbc_snb_datagen.jar

$HADOOP_HOME/bin/hadoop  jar $LDBC_SNB_DATAGEN_HOME/ldbc_snb_datagen.jar $LDBC_SNB_DATAGEN_HOME/params.ini


if [ $PARAM_GENERATION -eq 1 ]
then
	mkdir -p substitution_parameters
	python paramgenerator/generateparams.py $LDBC_SNB_DATAGEN_HOME substitution_parameters/
  	rm -f m0factors.txt
	rm -f m0friendList*
fi
```
The following variables are used to configure the script:
* **HADOOP_HOME**: points to where Hadoop was installed. Following our example, this folder is home/user/hadoop-2.6.0.
* **LDBC_SNB_DATAGEN_HOME**: points to the LDBC data generator folder.
* **PARAM_GENERATION**: indicates whether the parameters for SNB queries are generated. You should only use it with standard scaleFactor (e.g., SF 1). Always disable PARAMETER_GENERATION when using the data generator for non-standard input parameters (e.g., when you set numYears instead of using scaleFactor).

Finally, open `/home/user/hadoop-2.6.0/etc/hadoop/hadoop-env.sh` and set `JAVA_HOME` to point to your JDK folder.