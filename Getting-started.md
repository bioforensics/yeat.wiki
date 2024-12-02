## Installation

```
git clone https://github.com/bioforensics/yeat.git
cd yeat
conda env create -f environment.yml

# The following lines are for Linux only users
conda create -n yeat-metaMDBG -c bioconda "metamdbg>=1.0" -y
conda create -n yeat-velvet -c bioconda "perl-velvetoptimiser>=2.2" -y

conda activate yeat
pip install .
```

Users on other operating systems, such as macOS, will need to manually install a few packages by building them from source, as not all required packages are available via Anaconda. See instructions [here](https://github.com/bioforensics/yeat/wiki/Installing-packages-for-MacOS).

## Usage

```
yeat-auto short_reads --files {short_read1} {short_read2} > config.cfg
yeat --outdir {path} config.cfg
```

Run a simple YEAT job without a configuration file **for paired-end reads only**:

```
just-yeat-it --outdir {path} {short_read1} {short_read2}
```