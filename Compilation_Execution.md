## Compilation

The compilation uses [Apache Maven 3](http://maven.apache.org) to automatically detect and download the necessary dependencies. We provide a [`run.sh`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/run.sh) script that both automatically compiles and executes the generator.

## Workloads

For the LDBC SNB Interactive and BI workloads, Datagen uses the same configuration parameters and classes (`snb.interactive.*` for scale factors and `ldbc.snb.datagen.serializer.snb.interactive.*` for serializers).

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
* `ldbc.snb.datagen.generator.numThreads`
  * default: `1`
  * description: Sets the number of threads to use. Only works for pseudo-distributed mode

Besides these parameters, Datagen supports predefined configurations (`numPersons`, `startYear`, `numYears`, `degreeDistribution`, etc.), named scale factors, which serve to generate data at different scales for specific benchmarks such as the LDBC SNB or Graphalytics. The semantics of scale factors depend on the benchmark they belong to. Currently, the following scale factors are defined:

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

These scale factors are set by means of option `ldbc.snb.datagen.generator.scaleFactor`. Scale factors are loaded at the beginning of params.ini parsing. Comment with "#" other options affecting the amount of data generated not to conflict with them. If both the scale factor and the number of persons, start year or number of years are set, these later will have a higher priority.

An example of a configuration file (by number of persons, start year and number of years):

```
ldbc.snb.datagen.generator.numPersons:100000
ldbc.snb.datagen.generator.numYears:3
ldbc.snb.datagen.generator.startYear:2010
ldbc.snb.datagen.serializer.compressed:false
ldbc.snb.datagen.serializer.personSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonSerializer
ldbc.snb.datagen.serializer.invariantSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVInvariantSerializer
ldbc.snb.datagen.serializer.personActivitySerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonActivitySerializer
ldbc.snb.datagen.generator.numThreads:1
```

## Execution

To execute the LDBC data generator just type:

```bash
$ sh run.sh
```

**IMPORTANT: For the script to work properly and generate the parameter bindings for the queries, you'll need Python 2.7.**

You can find instructions on how to setup the run.sh script in the [[Configuration]] section.
