#Output

DATAGEN provides a mechanism to implement the serialization of the datasets. It allows the user to define their own formats or to ingest the data directly to a data store. This mechanism is based on three abstract classes, that have to be extended and specified in the configuration file as explained in 
this [page](https://github.com/ldbc-dev/ldbc_snb_datagen_0.2/wiki/Compilation_Execution). The abstract classes are the following, and only the initialize, close and the different versions (one for each entity) of the serialize method have to be implemented:

   * [PersonSerializer](https://github.com/ldbc-dev/ldbc_snb_datagen_0.2/blob/master/src/main/java/ldbc/snb/datagen/serializer/PersonSerializer.java): This class serializes the Persons, Knows, studyAt and workAt relationships.
   * [InvariantSerializer] (https://github.com/ldbc-dev/ldbc_snb_datagen_0.2/blob/master/src/main/java/ldbc/snb/datagen/serializer/InvariantSerializer.java): This class serializes all the entities that are independent of the dataset sizes, that is, tags, tagclasses, organizations and places.
   * [PersonActivitySerializer] (https://github.com/ldbc-dev/ldbc_snb_datagen_0.2/blob/master/src/main/java/ldbc/snb/datagen/serializer/PersonActivitySerializer.java): This class serializes all the entities related to person activity generation, that is, forums, posts, comments and likes.

Currently, by default we provide the CSVPersonSerializer, CSVInvariantSerializer and CSVPersonActivitySerializer classes, which are documented in the LDBC SNB benchmark [specification document](https://github.com/ldbc/ldbc_snb_docs).