### Sizes of SNB datasets

In the following table, we list the number of vertices/edges for SNB graphs of scale factors 1, 3, 10, 30, 100, 300 for the `snb.interactive` scale factor option (used for both the Interactive and the BI workload). These graphs can be automatically generated with the [`snb-generate-old.sh`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/snb-generate-old.sh) script, which uses the following parameter file:

```console
ldbc.snb.datagen.generator.scaleFactor:snb.interactive.$SCALE_FACTOR
ldbc.snb.datagen.serializer.personSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonSerializer
ldbc.snb.datagen.serializer.invariantSerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVInvariantSerializer
ldbc.snb.datagen.serializer.personActivitySerializer:ldbc.snb.datagen.serializer.snb.interactive.CSVPersonActivitySerializer
```

| release                                                               | D1/V      | D1/E       | D3/V       | D3/E        | D10/V      | D10/E       |
| :-------------------------------------------------------------------: | --------: | ---------: | ---------: | ----------: | ---------: | ----------: |
| [0.1.0](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.1.0) | 
| [0.2.0](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.0) | 
| [0.2.1](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.1) | 
| [0.2.2](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.2) | 
| [0.2.3](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.3) | 
| [0.2.4](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.4) | 
| [0.2.5](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.5) | 
| [0.2.6](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.6) | 
| [0.2.7](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.7) | 
| [0.2.8](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.8) | 

| release                                                               | D30/V     | D30/E      | D100/V     | D100/E      | D300/V     | D300/E      |
| :-------------------------------------------------------------------: | --------: | ---------: | ---------: | ----------: | ---------: | ----------: |
| [0.1.0](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.1.0) | | |
| [0.2.0](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.0) | | |
| [0.2.1](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.1) | 165,430 | 6,017,657 |
| [0.2.2](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.2) | 165,430 | 6,017,657 |
| [0.2.3](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.3) | 165,430 | 6,057,566 |
| [0.2.4](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.4) | 166,502 | 6,119,507 |
| [0.2.5](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.5) | 166,502 | 6,119,507 |
| [0.2.6](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.6) | 166,502 | 6,144,843 |
| [0.2.7](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.7) | 166,502 | 6,144,843 |
| [0.2.8](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.8) | 166,796 | 5,760,059 |
