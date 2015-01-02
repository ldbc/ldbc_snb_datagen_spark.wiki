#Compilation and Execution

##Compilation

The compilation uses [Apache Maven 3](http://maven.apache.org) to automatically detect and download the necessary dependencies. We provide a run.sh script that both automatically compiles and executes the generator.

##Generator parameters

The LDBC data generator is configured by means of the params.ini file, which is found at the LDBC data generator root folder. Set the parameters properly to meet your needs. There are two ways to configure the size of the desired data output: by setting the scale factor or by setting the number of persons, starting year and the number of years the data generated span. The params.ini file should look like the following:


| Option      | Default | Description |
| ----------- |:-------:| :---------- |
|  ldbc.snb.datagen.scaleFactor | 1       | The scale factor of the data to generate. Possible values are: 1, 3, 10, 30, 100, 300 and 1000|
|  ldbc.snb.datagen.serializer.personSerializer  | ldbc.snb.datagen.serializer.snb.interactive.CSVPersonSerializer | The class to serialize the persons and knows relationships of the network|
|  ldbc.snb.datagen.serializer.invariantSerializer  | ldbc.snb.datagen.serializer.snb.interactive.CSVInvariantSerializer | The class to serialize the persons and knows relationships of the network|
|  ldbc.snb.datagen.serializer.personActivitySerializer  | ldbc.snb.datagen.serializer.snb.interactive.CSVPersonActivitySerializer | The class to serialize the persons and knows relationships of the network|
|  ldbc.snb.datagen.serializer.compressed  | false   | Specifies to compress the output data in gzip. |
|  ldbc.snb.datagen.serializer.outputDir   | ./      | Specifies the folder to output the data.|
| ldbc.snb.datagen.serializer.updateStreams | false  | Specifies to generate the update streams of the network. If set to false, then the update portion of the network is output as static |
| ldbc.snb.datagen.numThreads  | 1 | Sets the number of threads to use. Only works for pseudo-distributed mode |
   
IMPORTANT: If you want to generate a network with a specific number of persons, years and start year, then you should specify the following options:

| Option      | Default | Description |
| ----------- |:-------:| :---------- |
| ldbc.snb.datagen.numPersons |        | The number of persons to generate |
| ldbc.snb.datagen.numYears  |      |  The amount of years of activity |
| ldbc.snb.datagen.startYear  |    | The start year of simulation. |

Two examples of configuration files:

### by Scale Factor

```
ldbc.snb.datagen.scaleFactor:1
ldbc.snb.datagen.serializer.compressed:false
ldbc.snb.datagen.serializer.personSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonSerializer
ldbc.snb.datagen.serializer.invariantSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVInvariantSerializer
ldbc.snb.datagen.serializer.personActivitySerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonActivitySerializer
ldbc.snb.datagen.numThreads:1

```

### by Number of persons, start year and number of years.

```
ldbc.snb.datagen.numPersons:100000
ldbc.snb.datagen.numYears:3
ldbc.snb.datagen.startYear:2010
ldbc.snb.datagen.serializer.compressed:false
ldbc.snb.datagen.serializer.personSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonSerializer
ldbc.snb.datagen.serializer.invariantSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVInvariantSerializer
ldbc.snb.datagen.serializer.personActivitySerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonActivitySerializer
ldbc.snb.datagen.numThreads:1
```

If both the scale factor and the number of persons, start year and number of years are set, numPersons, startYear and numYears have a higher priority.

##Execution

To execute the LDBC data generator just type: 
```
$ sh run.sh
```
You can find instructions on how to setup the run.sh script in the [Configuration](https://github.com/ldbc/ldbc_socialnet_bm/wiki/Configuration) section.

### Pseudo-Distributed mode

If you are running the LDBC data generator in Pseudo-Distributed mode, you will have to format and execute Hadoop services first. To format the Hadoop file system, go to your Hadoop installation folder and execute the following commands:

```
$ cd bin
$ ./hadoop namenode -format
```
To start the Hadoop services, go to your Hadoop installation folder and type:

```
$ cd bin
$ sh start-all.sh
```

Now, you can run the run.sh script. Finally, to stop Hadoop, type:

```
$ sh stop-all.sh
```
For more information, please visit this **[page](http://hadoop.apache.org/docs/r1.2.1/single_node_setup.html)**