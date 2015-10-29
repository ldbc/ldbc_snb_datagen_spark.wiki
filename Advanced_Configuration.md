# Advanced Configuration

Datagen supports configuring some parts of the data generation process. This allows the user to change the way the degree distribution of the Person friendship subgraph is generated, the way the edges between the Persons are created and how data is serialized.

## Degree Distribution

Datagen defines an interface to implement custom ways to generate friendship degree distributions for Persons. This interface can be found in the following file: ldbc.snb.datagen.generator.distribution.DegreeDistribution

This interface defines three methods: 
* initialize(Configuration conf): This is called once an instance implementing the interface is created at the beginning of the person generation process. The parameter conf is used to pass custom configuration parameters by means of the params.ini file, in the same way it is done for other parameters of Datagen.
* reset( long seed ): This method is called everytime Datagen needs to set the data generator into a determined state. This method must set the class implementing the DegreeDistribution interface into a state in such a way that two identical number of calls to the nextDegree() method after a call to reset with an identical seed, will procude the exact same sequence of numbers. This is done to guarantee determinism within Datagen.
* nextDegree(): This method is called each time we want to get a new degree for a Person.

In order to tell Datagen to use a particular DegreeDistribution implementation, add the following line in you params.ini file:
```
ldbc.snb.datagen.generator.distribution.degreeDistribution:<full java classpath of the implementation>
```
Datagen already includes several different degree distributions:
```
ldbc.snb.datagen.generator.distribution.AltmannDistribution
ldbc.snb.datagen.generator.distribution.DiscreteWeibullDistribution
ldbc.snb.datagen.generator.distribution.FacebookDegreeDistribution
ldbc.snb.datagen.generator.distribution.GeoDistribution
ldbc.snb.datagen.generator.distribution.ZipfDistribution
ldbc.snb.datagen.generator.distribution.MOEZipfDistribution
```
### AltmannDistribution
The Altmann Distribution accepts the following parameters

| Option      | Default | Description |
| ----------- |:-------:| :---------- |
|ldbc.snb.datagen.generator.distribution.AltmannDistribution.alpha | 0.4577 | The value of the parameter alpha of the Altmann Distribution|
|ldbc.snb.datagen.generator.distribution.AltmannDistribution.beta | 0.0162 | The value of the parameter beta of the Altmann Distribution |

### DiscreteWeibullDistribution
The Discrete Weibull Distribution accepts the following parameters

| Option      | Default | Description |
| ----------- |:-------:| :---------- |
|ldbc.snb.datagen.generator.distribution.DiscreteWeibullDistribution.alpha | 0.8505 | The value of the parameter beta of the Discrete Weibull Distribution|
|ldbc.snb.datagen.generator.distribution.DiscreteWeibullDistribution.p | 0.0205 | The value of the parameter p of the Discrete Weibull Distribution | 

### GeoDistribution
The Geometric Distribution accepts the following parameters

| Option      | Default | Description |
| ----------- |:-------:| :---------- |
|ldbc.snb.datagen.generator.distribution.GeoDistribution.alpha | 0.12 | The value of the parameter alpha of the Geometric Distribution|

### ZipfDistribution
The Zipf Distribution accepts the following parameters

| Option      | Default | Description |
| ----------- |:-------:| :---------- |
|ldbc.snb.datagen.generator.distribution.ZipfDistribution.alpha | 1.7 | The value of the parameter alpha of the Zipf Distribution|

### MOEZipfDistribution
The MOEZipf Distribution accepts the following parameters

| Option      | Default | Description |
| ----------- |:-------:| :---------- |
|ldbc.snb.datagen.generator.distribution.MOEZipfDistribution.alpha | 1.7 | The value of the parameter alpha of the MOEZipf Distribution|
|ldbc.snb.datagen.generator.distribution.MOEZipfDistribution.delta | 1.5 | The value of the parameter delta of the MOEZipf Distribution|

