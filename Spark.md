## User-facing Parameters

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

ldbc.snb.datagen.generator.numThreads:1
ldbc.snb.datagen.serializer.outputDir:./test_data/

TODO: determine whether these should be internal or user facing 
ldbc.snb.datagen.generator.distribution.degreeDistribution:ldbc.snb.datagen.generator.distribution.FacebookDegreeDistribution
ldbc.snb.datagen.generator.knowsGenerator:ldbc.snb.datagen.generator.generators.knowsgenerators.DistanceKnowsGenerator
ldbc.snb.datagen.generator.person.similarity:ldbc.snb.datagen.entities.dynamic.person.similarity.GeoDistanceSimilarity
ldbc.snb.datagen.serializer.compressed:false
ldbc.snb.datagen.serializer.socialNetworkDir:./social_network
ldbc.snb.datagen.serializer.hadoopDir:./hadoop

`interactive` mode only parameters
* `ldbc.snb.datagen.mode.bi.batches`
  + default: `1`
  + options: TODO: determine whether batches should be specified in size e.g. `5` or by time granularity e.g. `month`
  + description: This determines the number and size of batches in the BI workload
* `ldbc.snb.datagen.serializer.numUpdatePartitions`
  + default: `1`
  + description: This determines the number update streams (consisting of inserts and deletes) for the Interactive workload. 

`bi` mode only parameters
* 
* `ldbc.snb.datagen.mode.bi.deleteType`
  + default: `simple`
  + options: `simple` `complex`
  + description: This determines the type of delete operation included in the batches. 

## Internal Parameters

These should be set by the scale factor 
ldbc.snb.datagen.generator.numPersons:10000
ldbc.snb.datagen.generator.startYear:2010
ldbc.snb.datagen.generator.numYears:3

ldbc.snb.datagen.generator.deltaTime:10000
ldbc.snb.datagen.serializer.endlineSeparator:false
ldbc.snb.datagen.serializer.dateFormatter:ldbc.snb.datagen.util.formatter.StringDateFormatter
ldbc.snb.datagen.util.formatter.StringDateFormatter.dateTimeFormat:yyyy-MM-dd'T'HH:mm:ss.SSS+00:00
ldbc.snb.datagen.util.formatter.StringDateFormatter.dateFormat:yyyy-MM-dd
ldbc.snb.datagen.parametergenerator.python:python
ldbc.snb.datagen.parametergenerator.parameters:true

