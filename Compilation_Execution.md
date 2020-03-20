## Compilation and execution

The compilation uses [Apache Maven 3](http://maven.apache.org) to automatically detect and download the necessary dependencies. We provide the [`run.sh`](https://github.com/ldbc/ldbc_snb_datagen/blob/master/run.sh) script that both automatically compiles and executes the generator.

## Execution

To execute the LDBC data generator just type:

```bash
$ ./run.sh
```

**IMPORTANT: For the script to work properly and generate the parameter bindings for the queries, you'll need Python 2.7.**

You can find instructions on how to setup the `run.sh` script in the [[Configuration]] section.
