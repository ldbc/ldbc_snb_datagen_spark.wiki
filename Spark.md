## User-facing Parameters

TODO: remove prefixes

Users of the LDBC data generator specify configuration by means of the `params.ini` file. 

The `params.ini` file contains the following options:
* `ldbc.snb.datagen.mode`
  + default: `interactive`
  + options: `interactive` `bi` `graphalytics` `rawData`
  + description: The mode the datagen executes in.
* `ldbc.snb.datagen.generator.scaleFactor`
  + default: `snb.interactive.1` TODO: remove prefix in code
  + options: `0.1` `0.3` `1` `3` `10` `30` `100`
  + description: This determines the size of the generated data. Note `0.1` `0.3` are used for testing.
* `ldbc.snb.datagen.serializer.format`
  + default: `CsvBasic`
  + options: `CsvBasic` `CsvMergeForeign` `CsvComposite` `CsvCompositeMergeForeign`
  + description: This determines the serialization format of the data
* `ldbc.snb.datagen.generator.numThreads`
  + default: `1`
  + description: This determines the number of threads Hadoop using TODO: different now using Spark maybe?

`interactive` mode only parameters:
* `ldbc.snb.datagen.serializer.numUpdatePartitions`
  + default: `1`
  + description: This determines the number update streams (consisting of inserts and deletes) for the Interactive workload. 

`bi` mode only parameters:
* `ldbc.snb.datagen.mode.bi.batches`
  + default: `1`
  + options: TODO: determine whether batches should be specified in size e.g. `5` or by time granularity e.g. `month`
  + description: This determines the number and size of batches in the BI workload
* `ldbc.snb.datagen.mode.bi.deleteType`
  + default: `simple`
  + options: `simple` `complex`
  + description: This determines the type of delete operation included in the batches. 

`graphalytics` mode only parameters
* `ldbc.snb.datagen.generator.distribution.degreeDistribution`
  + default:`ldbc.snb.datagen.generator.distribution.FacebookDegreeDistribution`
  + options: TODO 
  + description: TODO

## Internal Parameters

These should are determined by the `ldbc.snb.datagen.generator.scaleFactor` 
* `ldbc.snb.datagen.generator.numPersons`
  + default: `10000`
  + description: the number of persons to generate 
* `ldbc.snb.datagen.generator.startYear`
  + default: `2010`
  + description: the start year of the simulation
* `ldbc.snb.datagen.generator.numYears`
  + default: `3`
  + description: the number of years to simulate

* `ldbc.snb.datagen.serializer.outputDir`
  + default:./social_network/

* `ldbc.snb.datagen.generator.deltaTime`
+ default: `10000` 
+ description: the minimum time between two operations
+ TODO: need to change to delta in code

TODO: document these
* `ldbc.snb.datagen.serializer.endlineSeparator`
  + default: `false`
* `ldbc.snb.datagen.serializer.dateFormatter`
  + default: `ldbc.snb.datagen.util.formatter.StringDateFormatter`
* `ldbc.snb.datagen.util.formatter.StringDateFormatter.dateTimeFormat`
  + default: `yyyy-MM-dd'T'HH:mm:ss.SSS+00:00`
* `ldbc.snb.datagen.util.formatter.StringDateFormatter.dateFormat`
  + `yyyy-MM-dd`
* `ldbc.snb.datagen.parametergenerator.python`
  + `python`
* ldbc.snb.datagen.parametergenerator.parameters
  + `true`
* `ldbc.snb.datagen.generator.knowsGenerator`
  + default: `ldbc.snb.datagen.generator.generators.knowsgenerators.DistanceKnowsGenerator`
* `ldbc.snb.datagen.generator.person.similarity`
  + default: `ldbc.snb.datagen.entities.dynamic.person.similarity.GeoDistanceSimilarity`
* `ldbc.snb.datagen.serializer.compressed`
  + default: `false`
* `ldbc.snb.datagen.serializer.socialNetworkDir`
  + default: `./social_network`
  + description TODO this might be a duplicate with `outputDir`
* `ldbc.snb.datagen.serializer.hadoopDir`
  + default: `./hadoop`
