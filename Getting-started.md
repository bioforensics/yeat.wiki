## Installation

```
git clone https://github.com/bioforensics/yeat.git
cd yeat
conda env create -f environment.yml
conda create -n yeat-verkko "verkko>=2.2" pulp=2.7 python=3.11
conda activate yeat
pip install .
```

MacOS
```
conda create -n yeat-megahit "megahit=1.2.9=hfbae3c0_0"
conda create -n yeat-myloasm rust cmake pkg-config
git clone https://github.com/bluenote-1577/myloasm --recurse-submodules  
cd myloasm
conda activate yeat-myloasm
CARGO_INSTALL_ROOT="$CONDA_PREFIX" cargo install --path .
conda deactivate
```

Linux
```
conda create -n yeat-megahit "megahit>=1.2"
conda create -n yeat-myloasm "myloasm>=0.2"
```

## Usage

```
yeat-auto {sample names} --seq-path {path to dir with Fastq files} > config.toml
# Check and edit config.toml before proceeding
yeat --outdir {path} config.toml
```

Run a simple YEAT job without a configuration file **for paired-end reads only**:

```
just-yeat-it --outdir {path} {short_read1} {short_read2}
```