Currently, the only algorithm in YEAT that supports hybrid assembly is `Unicycler`. To enable this mode, make the following changes to the configuration file:

- Add two types of reads to the sample:
    - Paired-end reads
    - Any type of long read

## Example

```
[samples.hybrid_Shigella_sonnei_53G]
illumina = "yeat/tests/data/short_reads_?.fastq.gz"
pacbio_hifi = "yeat/tests/data/long_reads_high_depth.fastq.gz"
skip_filter = true

[assemblers.unicycler_default]
algorithm = "unicycler"
```