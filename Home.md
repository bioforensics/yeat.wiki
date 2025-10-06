# <img src="https://github.com/user-attachments/assets/2c6de26a-bb07-4087-bd23-729927e15c7a" width="180" height="180" align="center"> YEAT

YEAT (**Y**our **E**verday **A**ssembly **T**ool) is a platform designed for end-to-end processing of genome assemblies with support for multiple technologies and read types (both short and long). It utilizes a Snakemake workflow to orchestrate data quality control, execution of one or more assembly algorithms, post-assembly quality control, and visualization. YEAT can be configured for one or more samples, one or more assembly algorithms per sample, and one or more parameter sets per algorithm. Deployment in an HPC environment can accelerate workflow processing by executing independent tasks in parallel.

**Table: Assembly algorithm compatibility with different read types and hybrid mode support**

| Assembler       | Illumina (Paired) | Illumina (Single) | PacBio HiFi | ONT Simplex | ONT Duplex | ONT Ultralong | Hybrid Mode |
|:---------------:|:-----------------:|:------------------:|:-----------:|:-----------:|:----------:|:--------------:|:-----------:|
| spades          | ✅                | ✅                 | ✅          | ✅          | ✅         | ✅             | ✅ – Paired-end + long reads only; no long-read-only support |
| megahit         | ✅                | ✅                 |             |             |            |                | ❌         |
| unicycler       | ✅                | ✅                 | ✅          | ✅          | ✅         | ✅             | ✅ – Paired/single Illumina + long reads supported |
| penguin         | ✅                | ✅                 |             |             |            |                | ❌         |
| flye            |                   |                    | ✅          | ✅          | ✅         | ✅             | ❌         |
| canu            |                   |                    | ✅          | ✅          | ✅         | ✅             | ❌         |
| hifiasm         |                   |                    | ✅          | ✅          | ✅         | ✅             | ❌         |
| hifiasm_meta    |                   |                    | ✅          | ✅          | ✅         | ✅             | ❌         |
| metamdbg        |                   |                    | ✅          | ✅          | ✅         | ✅             | ❌         |
| verkko          |                   |                    | ✅          | ✅          | ✅         | ✅             | ✅ – Requires any long read + ONT ultralong |
| myloasm        |                   |                    | ✅          | ✅          | ✅         | ✅             | ✅         |

**Notes on Hybrid Mode Support:**

- **Spades**: Can run in hybrid mode, but only when paired-end Illumina reads are provided. It does not support hybrid assembly with single-end reads, and cannot assemble with long reads alone.
- **Unicycler**: Supports hybrid assemblies using either paired or single-end Illumina reads, in combination with long reads (e.g., ONT or PacBio). Offers flexible input options for hybrid mode.
- **Verkko**: Can run in hybrid mode when any long-read data (e.g., PacBio HiFi or ONT) is combined with ONT ultralong reads. ONT ultralong is required to trigger hybrid mode behavior.

## References

1. <a id="reference-1"></a>Prjibelski, A., Antipov, D., Meleshko, D., Lapidus, A., & Korobeynikov, A. (2020). Using SPAdes de novo assembler. *Current Protocols in Bioinformatics*, 70, e102. doi: [10.1002/cpbi.102](https://doi.org/10.1002/cpbi.102)
2. <a id="reference-2"></a>Li, D., Luo, R., Liu, C.M., Leung, C.M., Ting, H.F., Sadakane, K., Yamashita, H. and Lam, T.W., 2016. MEGAHIT v1.0: A Fast and Scalable Metagenome Assembler driven by Advanced Methodologies and Community Practices. Methods.
3. <a id="reference-3"></a>Wick RR, Judd LM, Gorrie CL, Holt KE (2017) Unicycler: Resolving bacterial genome assemblies from short and long sequencing reads. PLOS Computational Biology 13(6): e1005595. https://doi.org/10.1371/journal.pcbi.1005595
4. <a id="reference-4"></a>PenguiN: Jochheim A, Jochheim FA, Kolodyazhnaya A, Morice E, Steinegger M, Soeding J. Strain-resolved de-novo metagenomic assembly of viral genomes and microbial 16S rRNAs. Microbiome 12, 187, (2024)
5. <a id="reference-6"></a>Mikhail Kolmogorov, Jeffrey Yuan, Yu Lin and Pavel Pevzner, "Assembly of Long Error-Prone Reads Using Repeat Graphs", Nature Biotechnology, 2019 [doi:10.1038/s41587-019-0072-8](https://doi.org/10.1038/s41592-020-00971-x)
6. <a id="reference-7"></a>Koren S, Walenz BP, Berlin K, Miller JR, Phillippy AM. [Canu: scalable and accurate long-read assembly via adaptive k-mer weighting and repeat separation](https://doi.org/10.1101/gr.215087.116). Genome Research. (2017). `doi:10.1101/gr.215087.116`
7. <a id="reference-8"></a>Cheng, H., Asri, M., Lucas, J., Koren, S., Li, H. (2024) Scalable telomere-to-telomere assembly for diploid and polyploid genomes with double graph. *Nat Methods*, **21**:967-970. https://doi.org/10.1038/s41592-024-02269-8
8. <a id="reference-9"></a>Feng, X., Cheng, H., Portik, D. et al. Metagenome assembly of high-fidelity long reads with hifiasm-meta. *Nat Methods* **19**, 671–674 (2022). https://doi.org/10.1038/s41592-022-01478-3
9. <a id="reference-10"></a>Gaetan Benoit, Sebastien Raguideau, Robert James, Adam M. Phillippy, Rayan Chikhi and Christopher Quince [High-quality metagenome assembly from long accurate reads with metaMDBG](https://www.nature.com/articles/s41587-023-01983-6), Nature Biotechnology (2023).
10. Rautiainen M, Nurk S, Walenz BP, Logsdon GA, Porubsky D, Rhie A, Eichler EE, Phillippy AM, Koren S. [Telomere-to-telomere assembly of diploid chromosomes with Verkko](https://doi.org/10.1038/s41587-023-01662-6). Nat Biotech. (2023). doi:10.1038/s41587-023-01662-6
11. Jim Shaw, Maximillian Marin, and Heng Li. [High-resolution metagenome assembly for modern long reads with myloasm](https://www.biorxiv.org/content/10.1101/2025.09.05.674543v1). bioRxiv (2025).