## Installation (for Linux only)

```
git clone https://github.com/bioforensics/yeat.git
cd yeat
conda env create -f environment.yml
conda create -n yeat-metaMDBG -c bioconda "metamdbg>=1.0" -y
conda create -n yeat-velvet -c bioconda "perl-velvetoptimiser>=2.2" -y
conda activate yeat
pip install .
```

## Usage

```
yeat-auto short_reads --files {short_read1} {short_read2} > config.cfg
yeat --outdir {path} config.cfg
```

Run a simple YEAT job without a configuration file for paired-end reads ***only***:

```
just-yeat-it --outdir {path} {short_read1} {short_read2}
```