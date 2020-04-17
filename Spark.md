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

