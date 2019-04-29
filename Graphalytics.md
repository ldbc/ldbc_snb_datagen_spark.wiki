### Changes

The following table contains the DATAGEN releases and their changes related to Graphalytics.

| release                                                                     | date       | changes                                                         |
|:----------------------------------------------------------------------------|------------|-----------------------------------------------------------------|
| [0.1.0](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.1.0)       | 2015-04-27 |                                                                 |
| [0.2.0](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.0)       | 2015-04-08 |                                                                 |
| [0.2.1](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.1)       | 2015-04-20 | scale factors for Graphalytics                                  |
| [0.2.2](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.2)       | 2015-10-27 | `graphalytics.CSVPersonSerializerWithWeights` serializer        |
| [0.2.3](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.3)       | 2015-10-27 | new scale factors for Graphalytics and readjusted existing ones |
| [0.2.4](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.4)       | 2015-11-02 | tunable clustering coefficients                                 |
| [0.2.5](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.5)       | 2015-11-03 |                                                                 |
| [0.2.6](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.6)       | 2016-06-20 | `graphalytics.CSVPersonSerializerExtended` serializer           |
| [0.2.7b](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.7-beta) | 2017-07-11 | gscale-based generation (initial implementation)                |
| [0.2.7](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.7)       | 2017-10-17 | gscale-based generation (stable implementation)                 |
| [0.2.8](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.8)       | 2018-01-18 |                                                                 |

### Sizes of datasets with "Facebook distribution"

In the following table, we list the number of vertices/edges for Graphalytics graphs of scale factors 30, 100, 300, adhering to a "Facebook distribution". These graphs can be automatically generated with the [`graphalytics-generate-old.sh`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/graphalytics-generate-old.sh) script.

| release                                                                     |       D30/V |          D30/E |        D100/V |          D100/E |        D300/V |          D300/E |
|:----------------------------------------------------------------------------|------------:|---------------:|--------------:|----------------:|--------------:|----------------:|
| [0.1.0](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.1.0)       |         N/A |            N/A |           N/A |             N/A |           N/A |             N/A |
| [0.2.0](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.0)       |         N/A |            N/A |           N/A |             N/A |           N/A |             N/A |
| [0.2.1](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.1)       | **650,000** | **30,845,741** | **1,800,000** |  **99,689,585** | **4,800,000** | **299,646,264** |
| [0.2.2](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.2)       | **592,500** | **29,970,158** | **1,670,000** | **100,291,564** | **4,350,000** | **299,446,981** |
| [0.2.3](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.3)       |     592,500 |     29,970,158 |     1,670,000 |     100,291,564 |     4,350,000 |     299,446,981 |
| [0.2.4](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.4)       |     592,500 | **30,361,660** |     1,670,000 | **101,716,179** |     4,350,000 | **304,036,710** |
| [0.2.5](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.5)       |     592,500 |     30,361,660 |     1,670,000 |     101,716,179 |     4,350,000 |     304,036,710 |
| [0.2.6](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.6)       |     592,500 | **30,338,404** |     1,670,000 | **101,747,778** |     4,350,000 | **304,035,394** |
| [0.2.7b](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.7-beta) | **593,750** | **30,374,544** | **1,562,500** |  **94,415,527** | **4,281,250** | **299,248,729** |
| [0.2.7](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.7)       |     593,750 | **30,402,030** |     1,562,500 |  **94,488,768** |     4,281,250 | **299,298,877** |
| [0.2.8](https://github.com/ldbc/ldbc_snb_datagen/releases/tag/v0.2.8)       |     593,750 |     30,402,030 |     1,562,500 |      94,488,768 |     4,281,250 |     299,298,877 |

Additionally, between versions 0.2.6 and 0.2.7, at commits [`e0a9f63`](https://github.com/ldbc/ldbc_snb_datagen/commit/e0a9f63d99a25be07f16c21c50f40ee3a78e4835) and later [`02c322d`](https://github.com/ldbc/ldbc_snb_datagen/commit/02c322d51d6a6946f8895b678748d75bc7d08cd0) the code contained a bug that caused it to generate an incorrect distribution (the change was introduced with the "gscale" option at commit [`c3da811`](https://github.com/ldbc/ldbc_snb_datagen/commit/c3da81183480db8d2d4b77eaeeebda7373a95116), but is executable at the aforementioned commits).
An example for this bug is that the Graphalytics D30 dataset had 593,750 vertices (the same value as all versions from 0.2.7), but with 30,374,544 edges instead of 30,402,030. This issue was fixed in [`e54c8b6`](https://github.com/ldbc/ldbc_snb_datagen/commit/e54c8b62ee4cf509ae47f43077d8e46b08576b2e).

### Converter scripts

Scripts to convert the output files to Graphalytics-compatible vertex and edge files are available in the [`graph-format-conversion`](https://github.com/ldbc/ldbc_graphalytics/tree/master/bin/utils/graph-format-conversion) directory.