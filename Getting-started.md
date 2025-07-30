## Installation

```
git clone https://github.com/bioforensics/yeat.git
cd yeat
conda env create -f environment.yml
conda create -n yeat-velvet -c bioconda "perl-velvetoptimiser" -y
conda create -n yeat-metamdbg -c bioconda "metamdbg" -y
conda activate yeat
pip install .
```

## Further Installation Instructions for Non-Linux Users

Users on operating systems other than Linux (e.g., macOS) will need to manually install some packages, as not all dependencies are available via Anaconda. Follow the [manual installation guide for macOS](https://github.com/bioforensics/yeat/wiki/Installing-packages-for-MacOS) for detailed instructions.

## Usage

```
yeat-auto {sample names} --seq-path {path to dir with Fastq files} > config.cfg
# Check and edit config.cfg before proceeding
yeat --outdir {path} config.cfg
```

Run a simple YEAT job without a configuration file **for paired-end reads only**:

```
just-yeat-it --outdir {path} {short_read1} {short_read2}
```