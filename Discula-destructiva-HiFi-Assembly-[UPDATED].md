* Received HiFi data from University of Washington 5/6/2024
* Path to raw data in ISAAC-NG: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw/HiFiRun_Improved_May2024/Discula_ps.SN.HFSS/r84046_20240503_231430_1_C01/hifi_reads`
* Long story short, the Revio malfunctioned during my first HiFi run from Feb 2024, and we were only able to generate a total of 327 Mbp instead of the expected 75-90 Gbp of data. UW offered to redo QC, library prep, and sequencing for free, so they redid the HiFi run in May 2024. This new run generated 93.51 Gbp of data. 


## Download data
I downloaded my raw HiFi data to the above directory in ISAAC-NG using Globus.

## Install hifiasm
I followed the installation documentation on the [hifiasm GitHub](https://github.com/chhylp123/hifiasm)
```
cd /lustre/isaac/proj/UTK0032/sniece/software
git clone https://github.com/chhylp123/hifiasm
cd hifiasm && make
```

## Pipeline
<details><summary> 01. PBTK (PacBio Toolkit): bam2fastq </summary>
<p>

* Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/01_pbtk_bam2fastq`
* Documentation: [https://github.com/PacificBiosciences/pbtk](https://github.com/PacificBiosciences/pbtk)
* We want to convert the bam we received from UW to a fastq that can be used as input for hifiasm

1. Link raw bam and the index file to current directory
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw/HiFiRun_Improved_May2024/Discula_ps.SN.HFSS/r84046_20240503_231430_1_C01/hifi_reads/m84046_240504_032440_s3.hifi_reads.bc2024.bam .

ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw/HiFiRun_Improved_May2024/Discula_ps.SN.HFSS/r84046_20240503_231430_1_C01/hifi_reads/m84046_240504_032440_s3.hifi_reads.bc2024.bam.pbi .
```

2. Conda install PBTK
```
conda create -n pbtk -c bioconda pbtk
```

3. Run PBTK
```
nano run_pbtk_bam2fastq.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_pbtk_bam2fastq
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=144:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"

conda activate pbtk

for file in *bam
do
        outfile=$(basename $file | sed 's/.bam//')
        bam2fastq -o $outfile $file &> log.txt
done
```

```
sbatch run_pbtk_bam2fastq.qsh
```
* this will generate a fastq.gz file from your bam file

</details>
</p>

<details><summary> 02. LongQC </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/02_longqc`

LongQC GitHub: [https://github.com/yfukasawa/LongQC](https://github.com/yfukasawa/LongQC)

1. Create LongQC environment using Conda.
```
conda create -n longqc -c conda-forge numpy=1.21 scipy=1.7 matplotlib=3.5 scikit-learn=1.0 pandas=1.3 jinja2=3.0 h5py=3.6 pysam=0.15 edlib=1.2 python-edlib=1.3
```

2. Run LongQC
```
nano run_longqc.qsh
```


```
eval "$(conda shell.bash hook)"
conda activate longqc

for file in *fastq.gz
do
        outdir=$(basename $file | sed 's/.fastq.gz/_longQC/')
        echo "file: $file"

        python LongQC-1.2.0c/longQC.py sampleqc \
                -x pb-hifi \
                -p 10 \
                -d \
                -o $outdir \
                $file
done
```
```
sbatch run_longqc.qsh
```

</details>
</p>

<details><summary> 03. Hifiasm (NO DOWNSAMPLING) </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm`

Documentation: [https://github.com/chhylp123/hifiasm](https://github.com/chhylp123/hifiasm)

I had ~2000x coverage with the raw data, so I had to downsample using seqtk and run hifiasm with different coverages (30x, 50x, 100x). All variations of hifiasm with the differing coverage are below.

1. Link the HiFi and Hi-C fastq files
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/01_pbtk_bam2fastq/m84046_240504_032440_s3.hifi_reads.bc2024.fastq.gz .
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hic_raw/*.fastq.gz .
```

2. Run hifiasm
```
nano run_hifiasm.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=32
#SBATCH --mem=1T
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=144:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

hifi_reads=m84046_240504_032440_s3.hifi_reads.bc2024.fastq.gz
hic_r1=23ddas111_1327065_S3HiC_R1.fastq.gz
hic_r2=23ddas111_1327065_S3HiC_R2.fastq.gz
outfile=dd_as111_assembly

echo "HiFi Reads: $hifi_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

/lustre/isaac/proj/UTK0032/sniece/software/hifiasm/hifiasm \
        -o $outfile \
        -t 32 \
        --hg-size 49m  \
        --n-hap 1 \
        --n-weight 10 \
        --f-perturb 100000 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_dd_as111.log
```
```
sbatch run_hifiasm.qsh
```
* `-o`: output file name
* `-t`: threads
* `--hg-size`: estimated haploid genome size used for inferring read coverage--used to get accurate homozygous read coverage during error correction
* `--n-hap`: specified the ploidy of your organism
* ` --n-weight`: rounds of reweighting Hi-C links-may improve phasing results
* `--f-perturb`: fraction to flip for perturbation-may improve phasing
* `.hic.p_ctg.gfa`: assembly graph of primary contigs
* `.hic.hap1.p_ctg.gfa`: fully phased contig graph of haplotype1 where each contig is fully phased
* `.hic.hap2.p_ctg.gfa`: fully phased contig graph of haplotype2 where each contig is fully phased
* I should have specified haploid, but hifiasm combines haplotypes anyways so I'm just going to look at this output and re-run later with the haploid flag

</details>
</p>


<details><summary> 03. Hifiasm (Downsampling) </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm`

Hifiasm Documentation: [https://github.com/chhylp123/hifiasm](https://github.com/chhylp123/hifiasm)

seqtk documentation: [https://github.com/lh3/seqtk](https://github.com/lh3/seqtk)

1. Install seqtk
```
conda create -n seqtk -c bioconda seqtk
conda activate seqtk
```

2. Run seqtk to downsample
```
nano 00_run_seqtk-downsample.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=32
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"

conda activate seqtk

fastq=m84046_240504_032440_s3.hifi_reads.bc2024.fastq.gz

for reads in 91078 151796 303593
do
  	seqtk \
               	sample \
                -s 100 \
                $fastq \
                $reads \
                > discula_$reads.fastq.gz
done

mv discula_91078.fastq.gz dd_as111_30X.fastq.gz
mv discula_151796.fastq.gz dd_as111_50X.fastq.gz
mv discula_303593.fastq.gz dd_as111_100X.fastq.gz
```
```
sbatch 00_run_seqtk-downsample.qsh
```
* For seqtk to run, you need to provide the number of sequences or reads for the desired coverage you want to downsample to.
* Estimated genome size = 49,000,000 bases
* Average read length (from QC report) = 16,140 bases
* Avg read length / genome size -> 49,000,000 bases / 16,140 bases = 3,035.9 reads / 1x coverage
* (3,035.9 reads / 1x coverage) * 30x = ~91,078 reads
* (3,035.9 reads / 1x coverage) * 50x = ~ 151796 reads
* (3,035.9 reads / 1x coverage) * 100x = ~ 303593 reads


Run hifiasm with downsampled 30x coverage
```
nano 01_run_hifiasm_30x.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=32
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

hifi_reads=dd_as111_30X.fastq.gz
hic_r1=23ddas111_1327065_S3HiC_R1.fastq.gz
hic_r2=23ddas111_1327065_S3HiC_R2.fastq.gz
outfile=dd_as111_30x_assembly

echo "HiFi Reads: $hifi_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

/lustre/isaac/proj/UTK0032/sniece/software/hifiasm/hifiasm \
        -o $outfile \
        -t 32 \
        --hg-size 49m  \
        --n-hap 1 \
        --n-weight 10 \
        --f-perturb 100000 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_dd_as111_30x.log
```
```
sbatch 01_run_hifiasm_30x.qsh
```

Run hifiasm with downsampled 50x coverage
```
nano 01_run_hifiasm_50x.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=32
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

hifi_reads=dd_as111_50X.fastq.gz
hic_r1=23ddas111_1327065_S3HiC_R1.fastq.gz
hic_r2=23ddas111_1327065_S3HiC_R2.fastq.gz
outfile=dd_as111_50x_assembly

echo "HiFi Reads: $hifi_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

/lustre/isaac/proj/UTK0032/sniece/software/hifiasm/hifiasm \
        -o $outfile \
        -t 32 \
        --hg-size 49m  \
        --n-hap 1 \
        --n-weight 10 \
        --f-perturb 100000 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_dd_as111_50x.log
```
```
sbatch 01_run_hifiasm_50x.qsh
```


Run hifiasm with downsampled 100x coverage
```
nano 01_run_hifiasm_100x.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=32
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

hifi_reads=dd_as111_100X.fastq.gz
hic_r1=23ddas111_1327065_S3HiC_R1.fastq.gz
hic_r2=23ddas111_1327065_S3HiC_R2.fastq.gz
outfile=dd_as111_100x_assembly

echo "HiFi Reads: $hifi_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

/lustre/isaac/proj/UTK0032/sniece/software/hifiasm/hifiasm \
        -o $outfile \
        -t 32 \
        --hg-size 49m  \
        --n-hap 1 \
        --n-weight 10 \
        --f-perturb 100000 \
        --n-perturb 0.25 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_dd_as111_100x.log
```
```
sbatch 01_run_hifiasm_100x.qsh
```

</details>
</p>


<details><summary> 04. BBMap Statistics </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/04_bbmap_stats`

Documentation: [https://sourceforge.net/projects/bbmap/](https://sourceforge.net/projects/bbmap/)


1. Install bbmap & gfatools
```
conda create -n bbmap -c bioconda bbmap
conda create -n gfatools -c bioconda gfatools
```

2. Soft link the .gfa files for each haplotype and the primary contig to the current directory
```
ln -s ../03_hifiasm/*.hic.hap1.p_ctg.gfa .
ln -s ../03_hifiasm/*hic.hap2.p_ctg.gfa .
ln -s ../03_hifiasm/*.hic.p_ctg.gfa .
```

3. Convert gfa to fasta using gfatools.
```
nano 01_run_gfa2fasta.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_gfa2fast_bbmap_stats
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate gfatools


# Convert gfa to fasta format
for GFA in *.p_ctg.gfa; do
        OUT=$(echo $GFA | sed 's/.gfa/.fasta/')
        gfatools gfa2fa $GFA > $OUT
done
```

```
sbatch 01_run_gfa2fasta.qsh
```

4. Run bbmap
```
02_run_bbmap.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_bbmap_stats
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate bbmap

for file in *.p_ctg.fasta
do
  	outfile=$(basename $file | sed 's/.fasta/.stats.txt/')
        /nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
                in=$file \
                > $outfile
done
```

```
sbatch 02_run_bbmap.qsh
```

5. Look through all the stats.txt files and compare.
```
for file in *stats.txt; do echo $file && cat $file; done
```

6. Create file to store bbmap stats.
```
for file in *stats.txt; do
    if [ "$file" != "bbmap_stats.txt" ]; then
        echo "$file"
        cat "$file"
    fi
done > bbmap_stats.txt
```

</details>
</p>


<details><summary> 05a. BUSCO </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/05a_busco`

Documentation: [https://busco.ezlab.org](https://busco.ezlab.org)


1. Link fasta file from primary assembly
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/04_bbmap_stats/*.hic.p_ctg.fasta .
```

2. Conda install BUSCO
```
conda create -n busco -c bioconda busco
conda activate busco
```

3. Determine lineage dataset.
```
busco --list-datasets
```
Discula destructiva taxonomy: ascomycota -> sordariomycetes
Choose `sordariomycetes_odb10`


4. Run BUSCO
```
nano run_busco.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_busco
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate busco

busco \
        -i dd_as111_100x_assembly.hic.p_ctg.fasta \
        -m genome \
        -l sordariomycetes_odb10 \
        -c 40 \
        --out d_as111_100x_assembly.hic.p_ctg.BUSCO
```

```
sbatch run_busco.qsh
```

100x
```
        ***** Results: *****
        C:95.7%[S:95.5%,D:0.2%],F:0.9%,M:3.4%,n:3817
        3654    Complete BUSCOs (C)
        3646    Complete and single-copy BUSCOs (S)
        8	Complete and duplicated BUSCOs (D)
        35	Fragmented BUSCOs (F)
        128     Missing BUSCOs (M)
        3817    Total BUSCO groups searched

        ***** Assembly Statistics: *****
        10	Number of scaffolds
        10	Number of contigs
        46885455        Total length
        0.000%  Percent gaps
        5 MB    Scaffold N50
        5 MB    Contigs N50
```

50x
```
        ***** Results: *****
        C:95.6%[S:95.4%,D:0.2%],F:0.9%,M:3.5%,n:3817
        3650    Complete BUSCOs (C)
        3642    Complete and single-copy BUSCOs (S)
        8	Complete and duplicated BUSCOs (D)
        35	Fragmented BUSCOs (F)
        132     Missing BUSCOs (M)
        3817    Total BUSCO groups searched

        ***** Assembly Statistics: *****
        11	Number of scaffolds
        11	Number of contigs
        46959582        Total length
        0.000%  Percent gaps
        5 MB    Scaffold N50
        5 MB    Contigs N50
```

30x
```
        ***** Results: *****
        C:95.7%[S:95.5%,D:0.2%],F:0.9%,M:3.4%,n:3817
        3654    Complete BUSCOs (C)
        3646    Complete and single-copy BUSCOs (S)
        8	Complete and duplicated BUSCOs (D)
        35	Fragmented BUSCOs (F)
        128     Missing BUSCOs (M)
        3817    Total BUSCO groups searched

        ***** Assembly Statistics: *****:
        11	Number of scaffolds
        11	Number of contigs
        46966045        Total length
        0.000%  Percent gaps
        5 MB    Scaffold N50
        5 MB    Contigs N50
```

</details>
</p>


<details><summary> 05b. Compleasm </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/05b_compleasm`

Documentation: [https://github.com/huangnengCSU/compleasm](https://github.com/huangnengCSU/compleasm)

Compleasm is supposed to be a faster and more accurate implementation of BUSCO. It still using the BUSCO lineages but implements a different aligner (mini-rot protein-to-genome). The article can be found [here](https://academic.oup.com/bioinformatics/article/39/10/btad595/7284108?login=false).

1. Install Compleasm
```
conda create -n compleasm -c conda-forge -c bioconda compleasm
```

2. Soft link fastas
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/04_bbmap_stats/*.hic.p_ctg.fasta .
```

3. Run Compleasm
```
run_compleasm.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_compleasm
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate compleasm

for assembly in *fasta
do
  	outfile=$(basename $assembly | sed 's/.fasta/.BUSCO/')

        compleasm \
                run \
                -a $assembly \
                -o $outfile \
                -t 10 \
                -l sordariomycetes
done
```

`-a`: input genome fasta
`-o`: output folder
`-t`: number of threads
`-l`: BUSCO lineage

```
sbatch run_compleasm.qsh
```

Results directories:

100x
```
/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/05b_compleasm/dd_as111_100x_assembly.hic.p_ctg.BUSCO/summary.txt
```
```
## lineage: sordariomycetes_odb10
S:97.30%, 3714
D:0.08%, 3
F:0.26%, 10
I:0.00%, 0
M:2.36%, 90
N:3817
```

S (single copy complete genes)
D (duplicated complete genes)
F (fragmented genes-only a portion of the gene is present and the rest can't be aligned)
I (fragmented genes-a section of the gene aligns to one position in the assembly while the remaining part aligns to another position)
M (missing genes)
N (total number of BUSCOs)

50x
```
/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/05b_compleasm/dd_as111_50x_assembly.hic.p_ctg.BUSCO/summary.txt
```
```
## lineage: sordariomycetes_odb10
S:97.30%, 3714
D:0.08%, 3
F:0.26%, 10
I:0.00%, 0
M:2.36%, 90
N:3817
```

30x
```
/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/05b_compleasm/dd_as111_30x_assembly.hic.p_ctg.BUSCO/summary.txt
```
```
## lineage: sordariomycetes_odb10
S:97.30%, 3714
D:0.08%, 3
F:0.26%, 10
I:0.00%, 0
M:2.36%, 90
N:3817
```

</details>
</p>




<details><summary> 05c. Merqury (genome assembly evaluation using k-mers) </summary>
<p>

Working Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/05c_merqury_kmer_analysis`

Documentation: [https://github.com/marbl/merqury](https://github.com/marbl/merqury)

1. Conda install merqury and required dependencies
```
conda create -n merqury -c bioconda -c conda-forge merqury
```
```
pip install argparse
```
```
conda activate merqury
conda install -c conda-forge r-scales
conda install -c conda-forge r-tidyverse
```

Make a directory for each downsampled iteration and soft link the genome assembly.
```
mkdir 30X
mkdir 50X
mkdir 100X
cd 30X
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/04_bbmap_stats/dd_as111_30x_assembly.hic.p_ctg.fasta .
```

2. Run `best_k.sh` script to find best k-mer size to use for running merqury
```
nano 01_best_kmer.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_best_kmer
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

MERQURY="/lustre/isaac/proj/UTK0032/sniece/software/merqury/merqury"
genome_size=47000000

# Find the best k-mer size for your genome

$MERQURY/best_k.sh \
       $genome_size \
       0.001
```

```
sbatch 01_best_kmer.qsh
```

Results: 
```
genome: 47000000
tolerable collision rate: 0.001
17.7252
```

I'm going to round down for the k-mer size and specify 17 in the below script.

3. Run Merqury
```
nano 02_run_merqury.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_merqury
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate merqury

module load R/4.2.0
Rscript -e "library(scales)"
Rscript -e "library(ggplot2)"
Rscript -e "library(argparse)"
Rscript -e "library(tidyverse)"

# Run settings
threads=10
mem=100G
kmer_size=17

# Set hard-cap for thread resources
export OMP_NUM_THREADS=$threads

# Set merqury path
#MERQURY="/lustre/isaac/proj/UTK0032/sniece/software/merqury/merqury"

# Set file paths
hifi_path=/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/01_pbtk_bam2fastq
hifi_reads=$hifi_path/m84046_240504_032440_s3.hifi_reads.bc2024.fastq.gz
assembly_path=/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/04_bbmap_stats
assembly_30X=$assembly_path/dd_as111_30x_assembly.hic.p_ctg.fasta

# Define file prefix
prefix="dd_as111_30X"

# Link reads and draft assembly for clarity on what files were processed.
ln -s $hifi_reads .
ln -s ${assembly_30X} .

# For T2T assemblies, it may be useful to create a hybrid database to remove k-mer errors
# see https://github.com/arangrhie/T2T-Polish/blob/master/merqury/README.md

# Build hifi-database for meryl
# Count 17-mers as estimated by meryl count in step 1
# HiFi
#meryl \
#        threads=$threads \
#        memory=$mem \
#        count k=$kmer_size $hifi_reads \
#        output $prefix\_hifi.k17.meryl

# Run merqury
# the first positional is the .meryl output file.
# the second is the draft assembly.
# the third is the output file.
merqury.sh \
	$prefix\_hifi.k17.meryl \
        ${assembly_30X} \
        merqury_hifi_$prefix
```

```
sbatch run_merqury.qsh
```

A `.png` was supposed to be generated from the histogram files made, but I was having issues with the R packages being loaded or found properly, so I will come back to that. Regardless, I still have the quality value and stats files that give me information about the completeness and error rate of my assembly.

**Examples of outputs that did work:**

* merqury_hifi_dd_as111_30x.qv

My quality value (71.4636) and error rate (7.13911e-08) for this assembly are great, so this helps verify the integrity of the assembly.
```
dd_as111_30x_assembly.hic.p_ctg  57  46965869  71.4636  7.13911e-08
```

1st column. assembly of interest

2nd column. k-mers uniquely found only in the assembly

3rd column. k-mers found in both assembly and the read set

4th column. QV

5th column. Error rate

 

* merqury_hifi_dd_as111_30x.completeness.stats

Based on the k-mer analysis, my 30X genome has 98.9169% completeness
```
dd_as111_30x_assembly.hic.p_ctg  all  43685248  44163601  98.9169
```

The remaining merqury k-mer stats will be in [this spreadsheet](https://docs.google.com/spreadsheets/d/1FhfEinSs8zWoisZn9Ed65BKP31MQmuHhWFVZW-ddPc0/edit#gid=2072724223). After running all 3 iterations, the 100X assembly had the highest quality assessment, so I will be moving forward with the 100X genome from here.

</details>
</p>

<details><summary> 06a. FCS-GX (v0.5.0): NCBI Contamination Screen </summary>
<p>

Working directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/06a_FCS-GX`

Installation directory: `/lustre/isaac/proj/UTK0032/sniece/software/FCS`

Documentation: [https://github.com/ncbi/fcs/wiki/FCS-GX](https://github.com/ncbi/fcs/wiki/FCS-GX)

1. Installation
Download FCS-GX
```
curl -LO https://github.com/ncbi/fcs/raw/main/dist/fcs.py
curl https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/releases/latest/fcs-gx.sif -Lo fcs-gx.sif
export FCS_DEFAULT_IMAGE=/lustre/isaac/proj/UTK0032/sniece/software/FCS/fcs-gx.sif
# see which version is installed: singularity inspect fcs-gx.sif
```

Download the FCS-GX database
```
curl -LO https://github.com/peak/s5cmd/releases/download/v2.0.0/s5cmd_2.0.0_Linux-64bit.tar.gz
tar -xvf s5cmd_2.0.0_Linux-64bit.tar.gz

LOCAL_DB="$(pwd)"
./s5cmd  --no-sign-request cp  --part-size 50  --concurrency 50 s3://ncbi-fcs-gx/gxdb/latest/all.* $LOCAL_DB
```

Check if the database is downloaded successfully to $LOCAL_DB:
```
ls "$LOCAL_DB"
```


2. Copy the primary assembly (singularity does noes like linked files)
```
cp ../04_bbmap_stats/dd_as111_100x_assembly.hic.p_ctg.fasta .
```

3. Run the NCBI FCS-GX Contamination Screen to detect contamination from foreign organisms in genome sequences
```
nano run_fcs-gx.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_fcs-gx
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

# I've included the following just to make sure all of the pathing is correct for the sif file/database.
export FCS_DEFAULT_IMAGE=/lustre/isaac/proj/UTK0032/sniece/software/FCS/fcs-gx.sif
SOURCE_DB_MANIFEST="https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/database/latest/all.manifest"
LOCAL_DB="/lustre/isaac/proj/UTK0032/sniece/software/FCS"

# Path to database
GXDB_LOC="/lustre/isaac/proj/UTK0032/sniece/software/FCS"

# NCBI Tax ID
taxonomy_id=148313

for file in *.fasta
do
  	python3 /lustre/isaac/proj/UTK0032/sniece/software/FCS/fcs.py screen genome \
                --fasta $file \
                --out-dir gx_out \
                --gx-db "$GXDB_LOC" \
                --tax-id $taxonomy_id \
                >& ./$outdir\_screen_fcs.log
done
```

```
sbatch run_fcs-gx.qsh
```

* This took just over 8 hours to run but run time can vary, so don't panic (anybody in the future who may be looking at this) if yours takes a while.
* Outputs:
```
/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/06a_FCS-GX/gx_out/dd_as111_100x_assembly.hic.p_ctg.148313.fcs_gx_report.txt
```
There were no hits, so we're contamination free as far as other organismal DNA goes!

</details>
</p>


<details><summary> 06b. FCS-ADAPTOR (v0.5.0): NCBI Contamination Screen </summary>
<p>

Working directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/06b_FCS-ADAPTOR`

Installation directory: `/lustre/isaac/proj/UTK0032/sniece/software/FCS`

Documentation: [https://github.com/ncbi/fcs/wiki/FCS-adaptor-quickstart](https://github.com/ncbi/fcs/wiki/FCS-adaptor-quickstart)

1. Installation
Download FCS-adaptor
```
curl -LO https://github.com/ncbi/fcs/raw/main/dist/run_fcsadaptor.sh
chmod 755 run_fcsadaptor.sh
curl https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/releases/latest/fcs-adaptor.sif -Lo fcs-adaptor.sif
# see which version is installed: singularity inspect fcs-adaptor.sif
```

```
cp ../04_bbmap_stats/dd_as111_100x_assembly.hic.p_ctg.fasta .
mkdir 100X_primary_adaptor_out
```

```
nano run_fcs-adaptor.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_fcs-adaptor
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

# Run FCS-adaptor
primary=$(ls -l *p*fasta)
echo $primary

/lustre/isaac/proj/UTK0032/sniece/software/FCS/run_fcsadaptor.sh --fasta-input $primary --output-dir 100X_primary_adaptor_out --euk --container-engine singularity --image fcs-adaptor.sif
```

```
sbatch run_fcs-adaptor.qsh
```

* Output file with cleaned adaptor sequences:
```
/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/06b_FCS-ADAPTOR/100X_primary_adaptor_out/cleaned_sequences/dd_as111_100x_assembly.hic.p_ctg.fasta
```


</details>
</p>


<details><summary> 07. Mitochondrial Genome Assembly </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome`
* Assembler: [OATK](https://github.com/c-zhou/oatk)
* I ran OATK on all 3 downsampled versions of my nuclear genomes (30X, 50X, 100X) with lower and higher end syncmer coverages for each.
* OATK only supports HiFi and Nanopore duplex data. Nanopore simplex and Pacbio CLR are not supported. (as of 5/14/2024)
* I'm constructing my own mtgenome assembly because there isn't really any related fungi to Discula destructiva that have fungal mtgenomes, so I'd rather construct my own to use for extracting potential mtDNA in the next step.


```
nano run_dd_mtgenome_oatk.qsh
```

```
#!/bin/bash
#SBATCH --job-name=oatk_dd_50x
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "Starting Step 1-HiFi Read Assembly" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/syncasm \
        -k 1001 \
        -c 500 \
        -t 20 \
        -o dd_50X_oatk \
        /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm/dd_as111_50X.fastq.gz \
&& \
echo "Starting Step 2-HMM Annotation" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmm_annotation \
        -t 20 \
        --nhmmscan /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmmer-3.4/src/nhmmscan \
        -o dd_50X_oatk.annot_mito.txt \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/OatkDB/v20230921/dikarya_mito.fam \
        dd_50X_oatk.utg.final.gfa \
&& \
echo "Starting Step 3-Mitochondrial Genome Extraction" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/pathfinder \
        -m dd_50X_oatk.annot_mito.txt \
        -o dd_50X_oatk \
        dd_50X_oatk.utg.final.gfa
```

```
sbatch run_dd_mtgenome_oatk.qsh
```

* `-k`: syncmer size (default: 1001. Around 1000 is good in most cases for HiFi data (default of 1001 to avoid palindromes)
* `-c`: syncmer coverage (Syncmers with coverages below the threshold will be excluded from the assembly graph. This is a important parameter for organelle genome assembly. A proper choice of this threshold will help filter out the nuclear genome and numts. As an empirical instruction, this parameter can be set as 5-10 times the value of nuclear sequence coverage)
* `-t`: threads
* `-m`: mitochondrion (MT) gene profile database
* Output files:
```
.utg.final.gfa           the gfa file for the final genome assembly
.mito.gfa                the subgraph for the MT genome (structure-solved gfa you will actually use if needed)
.annot_mito.txt          the MT gene annotation file for assembled sequences
.mito.bed                the gene annotation for the MT sequences
.mito.ctg.bed            the genome annotation for MT contigs
.mito.ctg.fasta          the structure-solved MT contigs (final fasta to be used in subsequent analyses)
```
* `.bed` files that come with OATK are coarse annotations. In principle, they should only be used to indicate the presence or absence of genes. Author suggests redoing the annotation whenever possible. For fungi, [mitoHiFi](https://github.com/marcelauliano/MitoHiFi) is another good option. For plant mitochondria, there isn't a great annotation tool to my knowledge, so that would probably take some testing/comparing.

I made a script to get some preliminary assembly stats based on the final fastas that were generated for each iteration of each downsamples input file.
```
nano mtgenome_stats.qsh
```

```
# Define the output file
output_file="dd_as111_mtgenome_stats.txt"

# Define the directories containing the files
directories=("dd_as111_100X_1000Xsyncmer" "dd_as111_50X_500Xsyncmer" "dd_as111_30X_300Xsyncmer" "dd_as111_100X_500Xsyncmer" "dd_as111_50X_250Xsyncmer" "dd_as111_30X_150Xsyncm$

# Loop through each directory
for dir in "${directories[@]}"; do
    echo "Processing directory: $dir" >> "$output_file"

    # Enter the directory
    cd "$dir" || { echo "Failed to enter directory $dir"; exit 1; }

    # Loop through each file in the directory
    for file in *.mito.ctg.fasta; do
        echo "Processing file: $file" >> "../$output_file"

        # Run grep command and redirect output to the output file
        grep ">" "$file" >> "../$output_file"

        # Add a line between each file
        echo "-----------------------------------------" >> "../$output_file"

    done

    # Return to the original directory
    cd ..
done
```

```
bash mtgenome_stats.qsh
```

```
Upper end syncmer threshold (nu cvg * 10)
-----------------------------------------
-----------------------------------------
Processing directory: dd_as111_100X_1000Xsyncmer
Processing file: dd_100X_oatk.mito.ctg.fasta
>ctg000001l     length=37486 wlength=42771526.0 nv=1 circular=false path=u2-
>ctg000002l     length=35038 wlength=37841040.0 nv=1 circular=false path=u1-
>ctg000003l     length=21713 wlength=23471753.0 nv=1 circular=false path=u4-
Total genome length: 94237
-----------------------------------------
Processing directory: dd_as111_50X_500Xsyncmer
Processing file: dd_50X_oatk.mito.ctg.fasta
>ctg000001l     length=31219 wlength=18825057.0 nv=1 circular=false path=u1-
>ctg000002l     length=20122 wlength=11187832.0 nv=1 circular=false path=u3-
Total genome length: 51341
-----------------------------------------
Processing directory: dd_as111_30X_300Xsyncmer
Processing file: dd_30X_oatk.mito.ctg.fasta
>ctg000001l     length=36030 wlength=13078890.0 nv=1 circular=false path=u0-
>ctg000002l     length=23603 wlength=7907005.0 nv=1 circular=false path=u3-
Total genome length: 59633
-----------------------------------------

Lower end syncmer threshold (nu cvg * 5)
-----------------------------------------
-----------------------------------------
Processing directory: dd_as111_100X_500Xsyncmer
Processing file: dd_100X_oatk.mito.ctg.fasta
>ctg000001c     length=232813 wlength=259120869.0 nv=1 circular=true path=u3-
Total genome length: 232813
-----------------------------------------
Processing directory: dd_as111_50X_250Xsyncmer
Processing file: dd_50X_oatk.mito.ctg.fasta
>ctg000001c     length=232813 wlength=128978402.0 nv=1 circular=true path=u3-
Total genome length: 232813
-----------------------------------------
Processing directory: dd_as111_30X_150Xsyncmer
Processing file: dd_30X_oatk.mito.ctg.fasta
>ctg000001c     length=232813 wlength=77759542.0 nv=1 circular=true path=u3-
Total genome length: 232813
-----------------------------------------
```

I did `diff` on all three assemblies that were the same size in order to see if there were any differences in the actual sequences, but there were no differences. I will move forward with using the assembly for 100X since that's the assembly I'm using for the nuclear genome-just for consistency.
```
# 100X vs 50X
diff dd_as111_100X_500Xsyncmer/*.mito.ctg.fasta dd_as111_50X_250Xsyncmer/*.mito.ctg.fasta
# 100X vs 30X
diff dd_as111_100X_500Xsyncmer/*.mito.ctg.fasta dd_as111_30X_150Xsyncmer/*.mito.ctg.fasta
# 50X vs 30X
diff dd_as111_50X_250Xsyncmer/*.mito.ctg.fasta dd_as111_30X_150Xsyncmer/*.mito.ctg.fasta
```
* This is an example of the output I got for all three. The only difference is the naming convention of the headers-not the actual sequences.
```
< >ctg000001c	length=232813 wlength=128978402.0 nv=1 circular=true path=u3-
---
> >ctg000001c	length=232813 wlength=77759542.0 nv=1 circular=true path=u3-
```

</details>


<details><summary> 07. Mitochondrial Remove From Nuclear Genome </summary>
<p>

Working directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/07_mitochondria_filtering`

Mtgenome assembly: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/dd_as111_100X_500Xsyncmer/dd_100X_oatk.mito.ctg.fasta`

1. Soft link the filtered primary assembly (from hifiasm->fcs-gx->fcs-adaptor) and the mtgenome from OATK.
```
ln -s ../06b_FCS-ADAPTOR/100X_primary_adaptor_out/cleaned_sequences/dd_as111_100x_assembly.hic.p_ctg.fasta .

ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/dd_as111_100X_500Xsyncmer/dd_100X_oatk.mito.ctg.fasta .
```

2. Run minimap to align mtgenome and nugenome
```
nano 01_run_minimap2mito.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_minimap2mito
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2

mitochondrial_genome=(dd_100X_oatk.mito.ctg.fasta)
primary_in=(dd_as111_100x_assembly.hic.p_ctg.fasta)
primary_mt_out=$(basename $primary_in | sed 's/.fasta/.mt_alignments.paf/')

# Mitochondrial alignments
minimap2 \
        -t 10 \
        -x asm5 \
        $mitochondrial_genome \
        $primary_in \
        > $primary_mt_out
```
```
sbatch 01_run_minimpa2mito.qsh
```


3. Use Meg's python script to pull out contigs with >90% coverage from the PAF alignments
```
nano 02_run_find_scaffolds_by_paf_coverage.qsh
```

```
#!/bin/bash
#SBATCH --job-name=find_scaffolds_by_paf_cvg
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

primary_in=$(ls *p*paf)
primary_out=$(basename $primary_in | sed 's/.mt_alignments.paf/.mt_list.txt/')

python3 ./find_scaffolds_by_paf_coverage.py $primary_in > $primary_out
```
```
sbatch 02_run_find_scaffolds_by_paf_coverage.qsh
```
* After looking into the generated `_list.txt` file:
```
lcl|ptg000010c  232813  232781
```

find_scaffolds_by_paf_coverage.py
```
import re, sys, getopt
import pandas as pd

##---------------------------------------------------------------------
##--- MAIN BODY -----
##---------------------------------------------------------------------
paf_file = str(sys.argv[1])
percent_cov = .90

paf_df = pd.read_csv(paf_file, sep='\t')
paf_df.columns = ['query','qlen','qstart','qend','strand','target','targetlen','targetstart','targetend','matches','alnlen','mqual','a1','a2','a3','a4','a5','a6']
paf_df_reduced = paf_df[['query','qlen','alnlen']]

#print(paf_df_reduced)

for name, group in paf_df_reduced.groupby('query'):
    qlen = group.iat[0,1]
    alnsum = group['alnlen'].sum()
    #print(name)
    #print(group)
    #print(qlen)
    #print(alnsum)
    #print('\n')
    if float(alnsum) > float(qlen * percent_cov):
        print(name+"\t"+str(qlen)+"\t"+str(alnsum))
```

4. Actually remove the contigs that have >90% coverage between the mt & nu genomes.

Copy the `remove_contigs_by_name.py` script
```
cp /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/scripts/remove_contigs_by_name.py .
```

```
nano 03_remove_contigs_by_name.qsh
```

```
#!/bin/bash
#SBATCH --job-name=remove_mt_contigs
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu


primary_mito_list=$(ls *p*list.txt)
primary_fasta=$(basename $primary_mito_list | sed 's/.mt_list.txt/.fasta/')

python3 ./remove_contigs_by_name.py $primary_mito_list $primary_fasta
```

```
sbatch 03_remove_contigs_by_name.qsh
```

* you should generate a `mt-filtered.fasta` file that represents the nuclear genome assembly that has mtDNA filtered out.
* the slurm output file states that 9 sequences (contigs/scaffolds in this case) were output (originally started with 10 contigs/scaffolds)

remove_contigs_by_name.py
```
#!/data/apps/python/3.2.1/bin/python
import re, sys, getopt, os
from Bio import SeqIO

list_file = str(sys.argv[1])
print("List file is ", list_file)

fasta_file = str(sys.argv[2])
print("Fasta file is ", fasta_file)

fasta_file_no_ext=os.path.splitext(fasta_file)[0]
new_fasta_file = fasta_file_no_ext+'_mt-filtered.fasta'

##-----------------------
## Get id list
idlist = []
with open(list_file) as f:
        for line in f:
                line = line.strip().split()
                idlist.append(line[0])
f.close

#print(idlist)

####-----------------------
### Iterate fasta file

inhandle = open(fasta_file)
outhandle = open(new_fasta_file, "w")
count = 0

for record in SeqIO.parse(inhandle, "fasta") :
        id = record.id
        id = re.sub('probe:Soybean:', '', id)
        id = re.sub(':\d+:\d+;$', '', id)
        #print id
        if not id in idlist:
                count += SeqIO.write(record, outhandle, "fasta")

inhandle.close()
outhandle.close()

print("%d sequences output" % count)
```

5. Run bbmap stats
```
nano 04_run_bbmap_stats.qsh 
```

```
#!/bin/bash
#SBATCH --job-name=run_bbmap_stats
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate bbmap

# Initialize the output file
output_file="assembly_bbmap_stats.txt"
echo "" > $output_file

# Loop through each FASTA file and append the stats to the output file
for file in *.fasta*
do
        # Print the filename to the output file
        echo $file >> $output_file
        
        # Generate stats for the current file and append to the output file
        /nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
                in=$file \
                >> $output_file
done
```

```
bash 04_run_bbmap_stats.qsh
```

* Output:
```
dd_100X_oatk.mito.ctg.fasta
A	C	G	T	N	IUPAC   Other   GC	GC_stdev
0.3371  0.1771  0.1461  0.3397  0.0000  0.0001  0.0002  0.3232  0.0000

Main genome scaffold total:             1
Main genome contig total:               1
Main genome scaffold sequence total:    0.233 MB
Main genome contig sequence total:      0.233 MB        0.001% gap
Main genome scaffold N/L50:             1/232.874 KB
Main genome contig N/L50:               1/232.871 KB
Main genome scaffold N/L90:             1/232.874 KB
Main genome contig N/L90:               1/232.871 KB
Max scaffold length:                    232.874 KB
Max contig length:                      232.871 KB
Number of scaffolds > 50 KB:            1
% main genome in scaffolds > 50 KB:     100.00%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                      1               1         232,874         232,871   100.00%
 100 KB                      1               1         232,874         232,871   100.00%


dd_as111_100x_assembly.hic.p_ctg.fasta
A	C	G	T	N	IUPAC   Other   GC	GC_stdev
0.2503  0.2493  0.2496  0.2508  0.0000  0.0000  0.0000  0.4989  0.0533

Main genome scaffold total:             10
Main genome contig total:               10
Main genome scaffold sequence total:    46.885 MB
Main genome contig sequence total:      46.885 MB       0.000% gap
Main genome scaffold N/L50:             4/5.597 MB
Main genome contig N/L50:               4/5.597 MB
Main genome scaffold N/L90:             7/4.388 MB
Main genome contig N/L90:               7/4.388 MB
Max scaffold length:                    8.889 MB
Max contig length:                      8.889 MB
Number of scaffolds > 50 KB:            10
% main genome in scaffolds > 50 KB:     100.00%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                     10              10      46,885,455      46,885,455   100.00%
 100 KB                     10              10      46,885,455      46,885,455   100.00%
 250 KB                      9               9      46,652,642      46,652,642   100.00%
 500 KB                      9               9      46,652,642      46,652,642   100.00%
   1 MB                      9               9      46,652,642      46,652,642   100.00%
 2.5 MB                      8               8      45,091,367      45,091,367   100.00%
   5 MB                      5               5      33,288,030      33,288,030   100.00%


dd_as111_100x_assembly.hic.p_ctg_mt-filtered.fasta
A	C	G	T	N	IUPAC   Other   GC	GC_stdev
0.2499  0.2499  0.2499  0.2503  0.0000  0.0000  0.0000  0.4998  0.0120

Main genome scaffold total:             9
Main genome contig total:               9
Main genome scaffold sequence total:    46.653 MB
Main genome contig sequence total:      46.653 MB       0.000% gap
Main genome scaffold N/L50:             4/5.597 MB
Main genome contig N/L50:               4/5.597 MB
Main genome scaffold N/L90:             7/4.388 MB
Main genome contig N/L90:               7/4.388 MB
Max scaffold length:                    8.889 MB
Max contig length:                      8.889 MB
Number of scaffolds > 50 KB:            9
% main genome in scaffolds > 50 KB:     100.00%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                      9               9      46,652,642      46,652,642   100.00%
  25 KB                      9               9      46,652,642      46,652,642   100.00%
  50 KB                      9               9      46,652,642      46,652,642   100.00%
 100 KB                      9               9      46,652,642      46,652,642   100.00%
 250 KB                      9               9      46,652,642      46,652,642   100.00%
 500 KB                      9               9      46,652,642      46,652,642   100.00%
   1 MB                      9               9      46,652,642      46,652,642   100.00%
 2.5 MB                      8               8      45,091,367      45,091,367   100.00%
   5 MB                      5               5      33,288,030      33,288,030   100.00%
```


6. I made a script to count the number of different bases between the filtered and unfiltered genome assemblies.

```
nano 05_calc_base_diff_filtered_vs_unfiltered.qsh
```

```
file1=(*filtered.fasta)
file2=(*hic.p_ctg.fasta)

count1=$(grep -v '^>' $file1 | tr -d '\n' | wc -c)

count2=$(grep -v '^>' $file2 | tr -d '\n' | wc -c)

difference=$((count1 - count2))

echo "Difference in number of bases: $difference"

# "grep -v '^>'"  filters out lines that start with >, which are the header lines in a FASTA file
# "tr -d '\n'" removes all newline characters from the remaining lines. This concatenates all sequence lines into a single continuous line.
# "wc -c" counts the number of characters in the resulting single line, which corresponds to the total number of bases.

```

```
bash 05_calc_base_diff_filtered_vs_unfiltered.qsh
```

* Output: 
```
Difference in number of bases: -232813
```

</details>
</p>


<details><summary> 08. Post-Filtering Assembly QC (BUSCO, Compleasm, Merqury) </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/08_filtered_genome_qc`
* Now that I have run NCBI's FCS-GX & FCS-ADAPTOR as well as filtered out mitochondrial reads, I am going to re-run some genome QC statistics to ensure that my filtered genome assembly still looks intact.

1. Soft link filtered genome assembly to working directory.
```
ln -s ../07_mitochondria_filtering/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.fasta .
```

2. Next I made a directory for busco, compleasm, and merqury within my working directory in order to copy the scripts and re-run QC.

BUSCO:
```
mkdir busco
cd busco
cp ../../05a_busco/run_busco.qsh .
```
```
nano run_busco.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_busco
#SBATCH --nodes=1
#SBATCH --ntasks=40
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate busco

busco \
        -i ../dd_as111_100x_assembly.hic.p_ctg_mt-filtered.fasta \
        -m genome \
        -l sordariomycetes_odb10 \
        -c 40 \
        --out dd_as111_100x_assembly.hic.p_ctg_mt-filtered.BUSCO
```
```
sbatch run_busco.qsh
```
    ---------------------------------------------------
    |Results from dataset sordariomycetes_odb10        |
    ---------------------------------------------------
    |C:95.7%[S:95.5%,D:0.2%],F:0.9%,M:3.4%,n:3817      |
    |3654    Complete BUSCOs (C)                       |
    |3646    Complete and single-copy BUSCOs (S)       |
    |8    Complete and duplicated BUSCOs (D)           |
    |35    Fragmented BUSCOs (F)                       |
    |128    Missing BUSCOs (M)                         |
    |3817    Total BUSCO groups searched               |
    ---------------------------------------------------


Compleasm:
```
mkdir compleasm
cd compleasm
cp ../../05b_compleasm/run_compleasm.qsh .
```
```
nano run_compleasm.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_compleasm
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate compleasm

for assembly in ../*fasta
do
  	outfile=$(basename $assembly | sed 's/.fasta/.BUSCO/')

        compleasm \
                run \
                -a $assembly \
                -o $outfile \
                -t 10 \
                -l sordariomycetes
done
```
```
sbatch run_compleasm.qsh
```
```
lineage: sordariomycetes_odb10
S:97.30%, 3714
D:0.08%, 3
F:0.26%, 10
I:0.00%, 0
M:2.36%, 90
N:3817
```


Merqury:
```
mkdir merqury
cd merqury
cp ../../05c_merqury/100X/01_best_kmer.qsh .
cp ../../05c_merqury/100X/run_merqury.qsh .
```
```
nano 01_best_kmer.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_best_kmer
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

MERQURY="/lustre/isaac/proj/UTK0032/sniece/software/merqury/merqury"
genome_size=47000000

# Find the best k-mer size for your genome

$MERQURY/best_k.sh \
       $genome_size \
       0.001
```
```
sbatch 01_best_kmer.qsh
```
Results:
* genome: 47000000
* tolerable collision rate: 0.001
* 17.7252

```
nano run_merqury.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_merqury
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate merqury

# Run settings
threads=10
mem=100G
kmer_size=17

# Set hard-cap for thread resources
export OMP_NUM_THREADS=$threads

# Set merqury path
#MERQURY="/pickett_flora/software/merqury"

# Set file paths
hifi_path=/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/01_pbtk_bam2fastq
hifi_reads=$hifi_path/m84046_240504_032440_s3.hifi_reads.bc2024.fastq.gz
assembly_path=/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/07_mitochondria_filtering
assembly_100X=$assembly_path/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.fasta

# Define file prefix
prefix="dd_as111_100X"

# Link reads and draft assembly for clarity on what files were processed.
ln -s $hifi_reads .
ln -s ${assembly_100X} .

# For T2T assemblies, it may be useful to create a hybrid database to remove k-mer errors a$
# see https://github.com/arangrhie/T2T-Polish/blob/master/merqury/README.md

# Build hifi-database for meryl
# Count 19-mers as estimated by meryl count in step 1
# HiFi
meryl\
      	threads=$threads \
        memory=$mem \
        count k=$kmer_size $hifi_reads \
        output $prefix\_hifi.k17.meryl

# ONT - Deprecated - Results in low QV
#meryl \
#        threads=$threads \
#        memory=$mem \
#        count k=$kmer_size $ont_reads \
#        output $prefix\_ont.k19.meryl

# Unify databases to exclude low frequency erroneous k-mers - Deprecated - Results in low Q$
#meryl union-sum \
#        threads=$threads \
#        memory=$mem \
#        [ greater-than 1 $prefix\_hifi.k19.meryl ] \
#        [ greater-than 1 $prefix\_ont.k19.meryl ] \
#        output $prefix\_hybrid.meryl

# Run merqury
# the first positional is the .meryl output file.
# the second is the draft assembly.
# the third is the output file.
merqury.sh \
	$prefix\_hifi.k17.meryl \
        ${assembly_100X} \
        merqury_hifi_$prefix
```
```
sbatch run_merqury.qsh
```
Results:
```
merqury_hifi_dd_as111_100X.qv
dd_as111_100x_assembly.hic.p_ctg_mt-filtered  10  46652498  78.9932  1.26089e-08
```
```
merqury_hifi_dd_as111_100X.completeness.stats
dd_as111_100x_assembly.hic.p_ctg_mt-filtered  all  43477418  44163601  98.4463
```


</details>
</p>

 
<details><summary> 09. YAHS: Hi-C Scaffolding </summary>


Directory:`/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/09_yahs`

1. Install YAHS and it's dependencies.
```
conda create -n yahs -c conda-forge -c bioconda yahs
conda activate yahs
conda install -c conda-forge openjdk
conda install -c bioconda picard
conda install -c bioconda bwa-mem2
conda install -c bioconda samtools
```

2. Link the filtered assembly to the Hi-C files (in my case, just on the primary assembly since Discula is haploid). This script and the following scripts were adapted from Zane's original script, which can be found [here](https://github.com/statonlab/StatonLabDocs/wiki/Fraxinus-americana-(male)-genome:-AM_46).
```
nano run_step1_map_HiC2Draft.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_yahs
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

# Dependencies
# 1. openjdk - java
# 2. picard
# 3. bwa-mem2
# 4. samtools

# Load environment
eval "$(conda shell.bash hook)"
conda activate yahs
module load samtools/1.16.1-gcc
module load bwa

###############################################################################################################
# Edit the following lines
###############################################################################################################
# Path to hic files
path2hic="/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hic_raw"
# Absolute path to draft assemblies
path2drafts="/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/07_mitochondria_filtering/*_mt-filtered.fasta"

################################################################################################################

# Link files
mkdir hic_fastq draft_assemblies
echo "Linking $path2hic/*fastq.gz into hic_fastq"
ln -s $path2hic/*fastq.gz ./hic_fastq
echo "Linking $path2drafts/*_mt-filtered.fasta draft_assemblies into draft_assemblies"
ln -s $path2drafts ./draft_assemblies

# Draft genome & index - Primary
contigs_ref_primary=($(ls -1 draft_assemblies/*.fasta))
contigs_fai_primary=($(echo "$path2primary/${contigs_ref_primary}.fai"))
contigs_bwa_primary=($(echo "$path2primary/${contigs_ref_primary}.bwt.2bit.64"))

# Draft genome & index - Hap2
#contigs_ref_2=($(ls -1 draft_assemblies/*.hap2*.fasta))
#contigs_fai_2=($(echo "$draft_assemblies/${contigs_ref_2}.fai"))
#contigs_bwa_2=($(echo "$draft_assemblies/${contigs_ref_2}.bwt.2bit.64"))

# Raw HiC reads
read_1=($(ls -1 hic_fastq/*_R1.fastq.gz))
read_2=($(echo "$read_1" | sed 's/_R1.fastq.gz/_R2.fastq.gz/'))

# BAM names
bam_out_primary=($(echo "$contigs_ref_primary" | sed 's/.fasta/.bam/'))
#bam_out_2=($(echo "$contigs_ref_2" | sed 's/.fasta/.bam/'))
base_primary=($(echo "$contigs_ref_primary" | sed 's/.fasta//'))
#base_2=($(echo "$contigs_ref_2" | sed 's/.fasta//'))

# Index scaffolded reference - Primary
if [ -e $contigs_fai_primary && $contigs_bwa_primary ]
then
        echo "Found draft genome index. Skipping bwa-mem2 and samtools indexing."
else
        samtools faidx $contigs_ref_primary
        bwa-mem2 index $contigs_ref_primary
fi

# Index scaffolded reference - Hap2
#if [ -e $contigs_fai_2 && $contigs_bwa_2 ]
#then
#        echo "Found draft genome indexes. Skipping bwa-mem2 and samtools indexing."
#else
#        samtools faidx $contigs_ref_2
#        bwa-mem2 index $contigs_ref_2
#fi
#
echo "The following files are being used for analysis."
echo "Draft Genome: $contigs_ref_primary"
echo "Draft Genome Samtool Index: $contigs_fai_primary"
echo "Draft Genome BWA Index: $contigs_bwa_primary"
echo "HiC Read 1: $read_1"
echo "HiC Read 2: $read_2"

# Map HiC to Reference & output as BAM - parameters taken from juicer
# processes 320000000 in each batch for reproducibility regardless of thread count
# -S - skip mate rescue
# -P - skip pairing (mate rescue performed unless -S also in use)
# -5 - for split alignment, take the alignment with the smallest coordinate as primary
# -M - mark shorter split hits as secondary

bwa-mem2 mem \
        -K 320000000 \
        -SP5M \
        -t 30 \
        $contigs_ref_primary \
        $read_1 \
        $read_2 \
        | samtools view -bSh > $bam_out_primary

# Samtools
# Ref1: https://www.researchgate.net/post/Samtools_markdup_for_duplicate_removal_or_Picard
# Ref2: https://www.htslib.org/algorithms/duplicate.html
# Sort by name, rather than position

samtools sort \
        -@ 30 \
        -n \
        -o ${base_primary}_namesorted.bam \
        $bam_out_primary

# Add ms and MC tags for markdup to use later
samtools fixmate \
        -m \
        ${base_primary}_namesorted.bam \
        ${base_primary}_namesorted_fixmate.bam

# Markdup needs position order
samtools sort \
        -o ${base_primary}_namesorted_fixmate_positionsort.bam \
        ${base_primary}_namesorted_fixmate.bam

# Finally mark duplicates. Use -r flag to remove duplicates, and -s to print stats.
samtools markdup \
        -s \
        ${base_primary}_namesorted_fixmate_positionsort.bam \
        ${base_primary}_sorted_markdups.bam

# Add read groups
picard \
        AddOrReplaceReadGroups \
        I=${base_primary}_sorted_markdups.bam \
        O=${base_primary}_sorted_markdups.RG.bam \
        RGSM=${base_primary}_sorted_markdups.bam \
        RGLB=${base_primary}_sorted_markdups.bam \
        RGPL=illumina \
        RGPU=${base_primary}_sorted_markdups.bam

### Hap 2 Pipeline ###

#echo "The following files are being used for analysis."
#echo "Draft Genome: $contigs_ref_2"
#echo "Draft Genome Samtool Index: $contigs_fai_2"
#echo "Draft Genome BWA Index: $contigs_bwa_2"
#echo "HiC Read 1: $read_1"
#echo "HiC Read 2: $read_2"

# Map HiC to Reference & output as BAM - parameters taken from juicer
# processes 320000000 in each batch for reproducibility regardless of thread count
# -S - skip mate rescue
# -P - skip pairing (mate rescue performed unless -S also in use)
# -5 - for split alignment, take the alignment with the smallest coordinate as primary
# -M - mark shorter split hits as secondary

#bwa-mem2 mem \
#        -K 320000000 \
#        -SP5M \
#        -t 60 \
#        $contigs_ref_2 \
#        $read_1 \
#        $read_2 \
#        | samtools view -bSh > $bam_out_2

# Samtools
# Ref1: https://www.researchgate.net/post/Samtools_markdup_for_duplicate_removal_or_Picard
# Ref2: https://www.htslib.org/algorithms/duplicate.html
# Sort by name, rather than position

#samtools sort \
#        -@ 30 \
#        -n \
#        -o ${base_2}_namesorted.bam \
#        $bam_out_2

# Add ms and MC tags for markdup to use later
#samtools fixmate \
#        -m \
#        ${base_2}_namesorted.bam \
#        ${base_2}_namesorted_fixmate.bam

# Markdup needs position order
#samtools sort \
#        -o ${base_2}_namesorted_fixmate_positionsort.bam \
#        ${base_2}_namesorted_fixmate.bam

# Finally mark duplicates. Use -r flag to remove duplicates, and -s to print stats.
#samtools markdup \
#        -s \
#        ${base_2}_namesorted_fixmate_positionsort.bam \
#        ${base_2}_sorted_markdups.bam

# Add read groups
#picard \
#        AddOrReplaceReadGroups \
#        I=${base_2}_sorted_markdups.bam \
#        O=${base_2}_sorted_markdups.RG.bam \
#        RGSM=${base_2}_sorted_markdups.bam \
#        RGLB=${base_2}_sorted_markdups.bam \
#        RGPL=illumina \
#        RGPU=${base_2}_sorted_markdups.bam
```
```
sbatch run_step1_map_HiC2Draft.qsh
```

3. Scaffold with YAHS
```
nano 02_run_step2_yahs_scaffolding.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_yahs
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

# Load environment
eval "$(conda shell.bash hook)"
conda activate yahs

path2drafts=draft_assemblies

primary_draft=$(ls -1 $path2drafts/*.p*fasta)
primary_bam=$(ls -1 $path2drafts/*.p*_markdups.RG.bam)
primary_out=$(echo "$primary_draft" | sed 's/.fasta//')

yahs \
        $primary_draft \
        $primary_bam \
        -e GATC,CTNAG,TTAA,GANTC \
        -o $primary_out \
        -q 10 \
        --no-mem-check
```
* These 4 enzymes specified are used in Phase Genomics' in-house protocol.
* DpnII GATC
* DdeI CTNAG
* MseI TTAA
* HinfI GANTC
```
sbatch 02_run_step2_yahs_scaffolding.qsh
```

4. Run a quick bbmap stats to get idea of the scaffolded genome.
```
nano 03_run_bbmap_stats.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_bbmap_stats
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate bbmap

# Initialize the output file
output_file="assembly_bbmap_stats.txt"
echo "" > $output_file

# Loop through each FASTA file and append the stats to the output file
for file in ./draft_assemblies/*.fa
do
        # Print the filename to the output file
        echo $file >> $output_file
        
        # Generate stats for the current file and append to the output file
        /nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
                in=$file \
                >> $output_file
done
```
```
sbatch 03_run_bbmap_stats.qsh
```
```
./draft_assemblies/dd_as111_100x_assembly.hic.p_ctg_mt-filtered_scaffolds_final.fa
A	C	G	T	N	IUPAC   Other   GC	GC_stdev
0.2502  0.2499  0.2499  0.2500  0.0000  0.0000  0.0000  0.4998  0.0431

Main genome scaffold total:             8
Main genome contig total:               10
Main genome scaffold sequence total:    46.653 MB
Main genome contig sequence total:      46.653 MB       0.001% gap
Main genome scaffold N/L50:             3/7.558 MB
Main genome contig N/L50:               4/5.597 MB
Main genome scaffold N/L90:             6/4.417 MB
Main genome contig N/L90:               7/4.313 MB
Max scaffold length:                    9.69 MB
Max contig length:                      8.889 MB
Number of scaffolds > 50 KB:            8
% main genome in scaffolds > 50 KB:     100.00%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                      8              10      46,653,042      46,652,642   100.00%
 100 KB                      8              10      46,653,042      46,652,642   100.00%
 250 KB                      7               9      46,405,042      46,404,642   100.00%
 500 KB                      7               9      46,405,042      46,404,642   100.00%
   1 MB                      7               9      46,405,042      46,404,642   100.00%
 2.5 MB                      7               9      46,405,042      46,404,642   100.00%
   5 MB                      5               6      37,675,789      37,675,589   100.00%
```

5. Generate Hi-C contact maps using `juicer pre` as suggested by YAHS. (Note: `juicer pre` is native to yahs, so you do not need to specify a path when you want to run `juicer pre` in Step 1. When you need to run Step 2, you will need to specify the path. Also, Discula is haploid, so I'm just working with the primary assembly but kept the `hap2` commands just for reference.) 
```
nano 04_run_step4_yahs_hic-maps.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_yahs
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

# Installing Juicer to software directory
# cd ../../../software/yahs
# wget https://s3.amazonaws.com/hicfiles.tc4ga.com/public/juicer/juicer_tools.1.9.9_jcuda.0.8.jar
# ln -s juicer_tools.1.9.9_jcuda.0.8.jar juicer_tools.jar

# Load Conda Environment & Samtools
eval "$(conda shell.bash hook)"
conda activate yahs
module load samtools/1.16.1-gcc

path2juicer=("/lustre/isaac/proj/UTK0032/sniece/software/yahs")
path2drafts=("/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/09_yahs/draft_assemblies")

# Draft genome & index - Primary
contigs_ref_primary=($(ls -1 $path2drafts/*.p*_final.fa))

# Hap1
#contigs_fai_primary=($(ls -1 $path2drafts/*_final.fa.fai))
contigs_fai_primary=($(ls -1 $path2drafts/*.fasta.fai))
#bam_markdup_1=($(ls -1 $path2drafts/*.hap1*_sorted_markdups.RG.bam))
base_primary=($(echo "$contigs_ref_primary" | sed 's/.fa//'))
outfile_primary=($(echo "$contigs_ref_primary" | sed 's/.fa/.out_JBAT/'))
hic2contigs_bin_primary=($(ls -1 $path2drafts/*.p*.bin))
scaffolds_final_agp_primary=($(echo "$contigs_ref_primary" | sed 's/.fa/.agp/'))

# Raw HiC reads
read_1=($(ls -1 hic_fastq/*_R1.fastq.gz))
read_2=($(echo "$read_1" | sed 's/_R1.fastq.gz/_R2.fastq.gz/'))

# Index scaffolded reference - Primary
if [ -e $contigs_fai_primary ]
then
    	echo "Found draft genome index. Skipping samtools indexing."
else
    	samtools faidx $contigs_ref_primary
fi


echo "$contigs_ref_primary"
echo "$contigs_fai_primary"
echo "$hic2contigs_bin_primary"
echo "$scaffolds_final_agp_primary"

# Step 1
juicer pre \
        -a \
        -o $outfile_primary \
        $hic2contigs_bin_primary \
        $scaffolds_final_agp_primary \
        $contigs_fai_primary \
        > ${outfile_primary}.log 2>&1

## Step 2
(java -jar -Xmx32G $path2juicer/juicer_tools.1.9.9_jcuda.0.8.jar pre \
        ${outfile_primary}.txt \
        ${outfile_primary}.hic.part \
        <(cat ${outfile_primary}.log  | grep PRE_C_SIZE | awk '{print $2" "$3}')) \
        && (mv ${outfile_primary}.hic.part ${outfile_primary}.hic)
```
```
sbatch 04_run_step4_yahs_hic-maps.qsh
```

</details>
</p>

<details><summary> 10. Juicer Toolbox (JBAT): Manual Correction </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/10_JBAT`


1. Copy the `_final.out_JBAT.assembly` and `_final.out_JBAT.hic` files (from both haplotypes if applicable) to your local computer and manually correct in Juicebox. 
* The Juicebox desktop application can be downloaded [here](https://github.com/aidenlab/Juicebox/wiki/Download)

2. After finishing manual corrections, export the assembly and secure copy it back to the server. You will also need to link the unscaffolded assemblies and leftover AGPs from the yahs directory.
```
scp dd_as111_100x_assembly.hic.p_ctg_mt-filtered_scaffolds_final.out_JBAT.review.assembly 'lwy647@login.isaac.utk.edu:/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/10_JBAT'
ln -s ../09_yahs/draft_assemblies/*fasta .
ln -s ../09_yahs/draft_assemblies/*liftover.agp .
```

3. Run `juicer post` to generate a manually corrected fasta from the `review.assembly` (this requires the liftover.agp and unscaffolded fasta file that was originally put through yahs).
```
nano run_juicer_post.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_juicer_post
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate yahs

#hifiasm_assembly_primary=($(ls -1 *.p*mt-filtered.fasta))
#review_assembly_primary=($(ls -1 *.p*review.assembly))
#liftover_agp_primary=($(ls -1 *.p*liftover.agp))
#postproc_assembly_primary=$(echo $review_assembly_primary | sed 's/.review.assembly//')

for draft_genome in *mt-filtered.fasta
do
        assembly=$(echo "$draft_genome" | sed 's/.fasta/_scaffolds_final.out_JBAT.review.assembly/')
        agp=$(echo "$draft_genome" | sed 's/.fasta/_scaffolds_final.out_JBAT.liftover.agp/')
        final_assembly=$(echo "$draft_genome" | sed 's/.fasta/.post-proc/')

        juicer post \
                -o $final_assembly \
                $assembly \
                $agp \
                $draft_genome
done
```
```
sbatch run_juicer_post.qsh
```
* This produced my final assembly fasta: `dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.fa`

</details>
</p>

<details><summary> 11. Final Assembly Stats (pre-gap closing) </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/11_final_assembly_stats/11_final_assembly_stats`

1. Soft link the `FINAL.fa` from 10_JBAT
```
ln -s ../10_JBAT/*.fa .
```

2. Copy over the scripts for bbmap, BUSCO, Compleasm, and merqury and rerun.
* results can be found in the same spreadsheet as mentioned earlier. [https://docs.google.com/spreadsheets/d/1FhfEinSs8zWoisZn9Ed65BKP31MQmuHhWFVZW-ddPc0/edit#gid=397169223](https://docs.google.com/spreadsheets/d/1FhfEinSs8zWoisZn9Ed65BKP31MQmuHhWFVZW-ddPc0/edit#gid=397169223)


bbmap
```
A	C	G	T	N	IUPAC   Other   GC	GC_stdev
0.2502  0.2499  0.2499  0.2500  0.0000  0.0000  0.0000  0.4998  0.0106

Main genome scaffold total:             8
Main genome contig total:               10
Main genome scaffold sequence total:    46.653 MB
Main genome contig sequence total:      46.653 MB       0.001% gap
Main genome scaffold N/L50:             4/5.597 MB
Main genome contig N/L50:               4/5.597 MB
Main genome scaffold N/L90:             7/4.417 MB
Main genome contig N/L90:               7/4.313 MB
Max scaffold length:                    8.889 MB
Max contig length:                      8.889 MB
Number of scaffolds > 50 KB:            8
% main genome in scaffolds > 50 KB:     100.00%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                      8              10      46,653,042      46,652,642   100.00%
  25 KB                      8              10      46,653,042      46,652,642   100.00%
  50 KB                      8              10      46,653,042      46,652,642   100.00%
 100 KB                      8              10      46,653,042      46,652,642   100.00%
 250 KB                      8              10      46,653,042      46,652,642   100.00%
 500 KB                      8              10      46,653,042      46,652,642   100.00%
   1 MB                      8              10      46,653,042      46,652,642   100.00%
 2.5 MB                      8              10      46,653,042      46,652,642   100.00%
   5 MB                      5               5      33,288,030      33,288,030   100.00%
```
* There is still 0.001% gaps in my assembly, so I'm going to try running tgsgapcloser to see if I can get a completely gapless assembly.

BUSCO:
```
---------------------------------------------------
    |Results from dataset sordariomycetes_odb10        |
    ---------------------------------------------------
    |C:95.6%[S:95.4%,D:0.2%],F:0.9%,M:3.5%,n:3817      |
    |3651    Complete BUSCOs (C)         	       |
    |3643    Complete and single-copy BUSCOs (S)       |
    |8    Complete and duplicated BUSCOs (D)           |
    |34    Fragmented BUSCOs (F)                       |
    |132    Missing BUSCOs (M)                         |
    |3817    Total BUSCO groups searched               |
    ---------------------------------------------------
```

Compleasm:
```
S:97.30%, 3714
D:0.08%, 3
F:0.26%, 10
I:0.00%, 0
M:2.36%, 90
N:3817
```

Merqury:

merqury_hifi_dd_as111_100X.completeness.stats
```
dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL    all     43477402        44163601        98.4462
```
merqury_hifi_dd_as111_100X.qv
```
dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL    10	46652482        78.9932 1.26089e-08
```

</details>
</p>


<details><summary> 12. TGS-GapCloser </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/12_tgsgapcloser`

1. Copy the `FINAL.fa` assembly and the raw hifi reads. (I'm just going to use the downsampled (100X) raw hifi reads to see how that does with closing the gaps.
```
cp ../11_final_assembly_stats/*.FINAL.fa .
cp ../03_hifiasm/dd_as111_100X.fastq.gz .
```
2. Convert the raw hifi `fastq` to `fasta`
```
nano 01_run_fastq2fasta.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_yahs
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate seqtk

seqtk seq -a dd_as111_100X.fastq.gz > dd_as111_100X.fasta
```
```
sbatch 01_run_fastq2fasta.qsh
```

3. Install TGS-GapCloser
```
conda create -n tgsgapcloser
conda activate tgsgapcloser
conda install -c bioconda minimap2
conda install -c bioconda tgsgapcloser
```

4. Run TGS-GapCloser
```
nano 02_run_tgsgapcloser.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_yahs
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=300G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate tgsgapcloser

#samtools_path=/home/zsmith10/miniconda3/envs/tgsgapcloser/bin/samtools
#pilon_path=/home/zsmith10/miniconda3/envs/tgsgapcloser/bin/pilon
#racon_path=/home/zsmith10/miniconda3/envs/tgsgapcloser/bin/racon
#java_path=/home/zsmith10/miniconda3/envs/tgsgapcloser/bin/java


for reference_fasta in *.FINAL.fa
do
  	pb_reads=$(ls -1 *100X.fasta)
        out_prefix=$(echo $reference_fasta | sed 's/.fa/.tgsgapcloser/')

        echo $reference_fasta
        echo $pb_reads
        echo $out_prefix

        tgsgapcloser \
                --scaff $reference_fasta \
                --reads $pb_reads \
                --output $out_prefix \
                --ne \
                --minmap_arg '-x asm20' \
                --thread 30 \
                >$out_prefix.log 2>$out_prefix.err
done

#                --pilon $pilon_path \
#                --racon $racon_path \
#                --samtools $samtools_path \
#                --java $java_path \
#                --tgstype ont \
```
```
sbatch 02_run_tgsgapcloser.qsh
```
The main outputs to look at will be the `.scaff_seqs` (the final assembly after gap filling) & the `.gap_fill_details` (details about how the final assembly was assembled/gaps were filled) files.

```
nano dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.gap_fill_detail
>scaffold_1                       
1            4387559  S  1        4387559
>scaffold_2                       
1            5302169  S  1        5302169
>scaffold_3                       
1            8889346  S  1        8889346
>scaffold_4                       
1            7558258  S  1        7558258
>scaffold_5                       
1            5940982  S  1        5940982
>scaffold_6                       
1            5597275  S  1        5597275
>scaffold_7                       
1            2855234  S  1        2855234
2855235      2857211  F           
2857212      4418486  S  2855435  4416709
>scaffold_8                       
1            248000   S  1        248000
248001       4560544  S  248201   4560744
```

5. Run bbmap to see if there are any gaps remaining
```
nano 03_run_bbmap_stats.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_yahs
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate bbmap

for file in *.scaff_seqs
do
  	outfile=$(basename $file | sed 's/.scaff_seqs/scaff_seqs.stats.txt/')
        /nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
                in=$file \
                > $outfile
done
```
```
sbatch 03_run_bbmap_stats.qsh
```

Results:
```
A	C	G	T	N	IUPAC   Other   GC	GC_stdev
0.2502  0.2499  0.2499  0.2500  0.0000  0.0000  0.0000  0.4998  0.0106

Main genome scaffold total:             8
Main genome contig total:               8
Main genome scaffold sequence total:    46.655 MB
Main genome contig sequence total:      46.655 MB       0.000% gap
Main genome scaffold N/L50:             4/5.597 MB
Main genome contig N/L50:               4/5.597 MB
Main genome scaffold N/L90:             7/4.418 MB
Main genome contig N/L90:               7/4.418 MB
Max scaffold length:                    8.889 MB
Max contig length:                      8.889 MB
Number of scaffolds > 50 KB:            8
% main genome in scaffolds > 50 KB:     100.00%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                      8               8      46,654,619      46,654,619   100.00%
  25 KB                      8               8      46,654,619      46,654,619   100.00%
  50 KB                      8               8      46,654,619      46,654,619   100.00%
 100 KB                      8               8      46,654,619      46,654,619   100.00%
 250 KB                      8               8      46,654,619      46,654,619   100.00%
 500 KB                      8               8      46,654,619      46,654,619   100.00%
   1 MB                      8               8      46,654,619      46,654,619   100.00%
 2.5 MB                      8               8      46,654,619      46,654,619   100.00%
   5 MB                      5               5      33,288,030      33,288,030   100.00%
```
* There are no gaps in my assembly now, which is great. I'm going to rerun BUSCO, compleasm, and merqury one last time on the this nuclear genome, but I'm also going to make a new fasta file where I add my mitochondrial genome to the end of my nuclear genome and run all the stats on that as well-to compare stats with and without the mitochondrial genome addition.


</details>
</p>


<details><summary> 13. tidk (0.2.65): telomere identification </summary>
<p>

* Working Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/13_tidk_telomere_identification`
* Tidk Documentation: [https://github.com/tolkit/telomeric-identifier](https://github.com/tolkit/telomeric-identifier)

1. Copy over genome fasta (post-gap closing) and add `fasta` suffix.
```
cp ../12_tgsgapcloser/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs .
mv dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta
```

2. Run tidk search.
```
nano 01_run_tidk.qsh
```
```
#!/bin/bash
#SBATCH --job-name=tidk
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=03:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate tidk

tidk search \
        --string CCCTAA \
        --output dd_as111_telomere \
        --dir "$PWD" \
        dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta
```
* CCCTAA is the reverse complement of the fungal telomere sequence, TTAGGG. 
```
sbatch 01_run_tidk.qsh
```
* This will produce a tsv file with counts of occurences of your telomere sequence in windows across the genome.

2. Plot ccurences of your telomere sequence across each chromosome.
```
nano 02_plot_telomeres.qsh
```
```
#!/bin/bash
#SBATCH --job-name=tidk
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=03:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate tidk

tidk plot \
        --tsv dd_as111_telomere_telomeric_repeat_windows.tsv \
        --output dd_as111_telomere_plot
```
```
sbatch 02_plot_telomeres.qsh
```
* If all of your telomeres are placed correctly and present at the beginning and ending of each chromosome, you should have something like what I have.
[dd_as111_telomere_plot.svg.pdf](https://github.com/user-attachments/files/19267621/dd_as111_telomere_plot.svg.pdf)

</details>
</p>


<details><summary> 14. Final Assembly Stats (post-gap closing) </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/14_final_assembly_stats_postgapclosing`

1. Link over the final, filtered gap-closed nuclear assembly and the mitochondrial assembly.
```
ln -s ../12_tgsgapcloser/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs .
ln -s ../07_mitochondria_filtering/dd_100X_oatk.mito.ctg.fasta .
``` 

2. Rename the nuclear assembly to have the `.fasta` extension
```
mv dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta
```

3. Combine the nuclear and mitochondrial assemblies together into a new file to compare genome stats with just the nuclear assembly.
```
cat dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta dd_100X_oatk.mito.ctg.fasta > dd_as111_100x_final_nu_final_mt_combined.fasta
```

4.  Re-run bbmap, BUSCO, compleasm, and merqury
```
sbatch run_bbmap_stats_nu_mt.qsh
sbatch run_bbmap_stats_nu.qsh
sbatch run_busco-sordariomycetes_nu_mt.qsh
sbatch run_busco-sordariomycetes_nu.qsh
sbatch run_busco-ascomycota_nu_mt.qsh
sbatch run_busco-ascomycota_nu.qsh
sbatch run_compleasm-sordariomycetes_nu_mt.qsh
sbatch run_compleasm-sordariomycetes_nu.qsh
sbatch run_compleasm-ascomycota_nu_mt.qsh
sbatch run_compleasm-ascomycota_nu.qsh
sbatch run_merqury_nu_mt.qsh
sbatch run_merqury_nu.qsh
```

As with the previous assembly stats, they will be listed here: [https://docs.google.com/spreadsheets/d/1FhfEinSs8zWoisZn9Ed65BKP31MQmuHhWFVZW-ddPc0/edit#gid=1145101668](https://docs.google.com/spreadsheets/d/1FhfEinSs8zWoisZn9Ed65BKP31MQmuHhWFVZW-ddPc0/edit#gid=1145101668)

</details>
</p>


<details><summary> 15. Final Genome Locations </summary>
<p>

* Final T2T nuclear genome assembly (after FCS-GX, FCS-ADAPTOR, mito removal, scaffolded, gaps closed):
```
/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/15_final_genome_files/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta
```

* Final T2T nuclear genome assembly (after FCS-GX, FCS-ADAPTOR, mito removal, scaffolded, gaps closed) with mitochondrial genome added (I used `cat` to add the mtgenome to the end of the nuclear genome fasta, so it's just an additional contig int the fasta file):
```
/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/15_final_genome_files/dd_as111_100x_final_nu_final_mt_combined.fasta
```

</details>
</p>