### Support for Hybrid Assembly

To enable hybrid assembly, add the following to the configuration file.

1. Add two read types to a sample:
    - Paired-end reads
    - Any type of long read
2. Set the Unicycler assembly `"mode"` to `"hybrid"`.