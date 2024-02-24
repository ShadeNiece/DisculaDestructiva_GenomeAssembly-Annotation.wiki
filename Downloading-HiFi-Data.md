* received HiFi data from University of Washington 2/23/2024
* path to raw data in ISAAC-NG: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw`
* path to actual HiFi reads:
`/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw/23_DD_AS1112.SN/r84046_20240216_212323_1_B01/hifi_reads`
* long story short, the Revio malfunctioned during my HiFi run, and we were only able to generate a total of 327 Mbp instead of the expected 75-90 Gbp of data. UW offered to redo QC, library prep, and sequencing for free but gave me the data to see how we feel about it. If it does for some reason end up being fine, we might just stick with it. TBD below...

## 1. Download data
I downloaded my raw HiFi data to the above directory in ISAAC-NG using Globus.

## 2. Install hifiasm
I followed the installation documentation on the [hifiasm GitHub](https://github.com/chhylp123/hifiasm)
```
cd /lustre/isaac/proj/UTK0032/sniece/software
git clone https://github.com/chhylp123/hifiasm
cd hifiasm && make
```

## 3. PBTK (PacBio Toolkit): bam2fastq
* Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/01_pbtk_bam2fastq`
* Documentation: [https://github.com/PacificBiosciences/pbtk](https://github.com/PacificBiosciences/pbtk)
* We want to convert the bam we received from UW to a fastq that can be used as input for hifiasm

1. Link raw bam to current directory
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw/23_DD_AS1112.SN/r84046_20240216_212323_1_B01/hifi_reads/*.unassigned* .
```

2. Conda install PBTK
```
conda create -n pbtk -c bioconda pbtk
```

3. Run PBTK
Note: I only have one bam due to the sequencing debacle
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
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"

conda activate pbtk

for file in *bam
do
        outfile=$(basename $file | sed 's/.bam//')
        bam2fastq -o $outfile $file
done
```

```
sbatch run_pbtk_bam2fastq.qsh
```
* this will generate a fastq.gz file from your bam file

## 4. LongQC

## 5. Hifiasm
Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm`
Documentation: [https://github.com/chhylp123/hifiasm](https://github.com/chhylp123/hifiasm)

1. Link the HiFi and Hi-C fastq files
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/01_pbtk_bam2fastq/*.fastq.gz .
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
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

hifi_reads=m84046_240216_233301_s2.hifi_reads.unassigned.fastq.gz
hic_r1=23ddas111_1327065_S3HiC_R1.fastq.gz
hic_r2=23ddas111_1327065_S3HiC_R2.fastq.gz
outfile=dd_as111_assembly

echo "HiFi Reads: $hifi_reads"
echo "ONT Reads: $ont_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

/lustre/isaac/proj/UTK0032/sniece/software/hifiasm/hifiasm \
        -o $outfile \
        -t 32 \
        --hg-size 49m  \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_dd_as111.log
```
* .hic.p_ctg.gfa: assembly graph of primary contigs
* .hic.hap1.p_ctg.gfa: fully phased contig graph of haplotype1 where each contig is fully phased
* .hic.hap2.p_ctg.gfa: fully phased contig graph of haplotype2 where each contig is fully phased
* I should have specified haploid, but hifiasm combines haplotypes anyways so I'm just going to look at this output and re-run later with the haploid flag

## 6. Convert gfa to fasta and get stats
1. Install bbmap
```
conda create -n bbmap -c bioconda bbmap
```

2. Convert gfa to fasta and run bbmap
```
#!/bin/bash
#SBATCH --job-name=run_gfa2fast_bbmap_stats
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

conda activate bbmap

# convert gfa to fasta - primary contigs
awk '/^S/{print ">"$2;print $3}' \
dd_as111_assembly.hic.p_ctg.gfa \
> dd_as111_assembly.hic.p_ctg.fa

# convert gfa to fasta - primary haplotype
awk '/^S/{print ">"$2;print $3}' \
dd_as111_assembly.hic.hap1.p_ctg.gfa \
> dd_as111_assembly.hic.hap1.p_ctg.fa

# convert gfa to fasta - alternative haplotype
awk '/^S/{print ">"$2;print $3}' \
dd_as111_assembly.hic.hap2.p_ctg.gfa \
> dd_as111_assembly.hic.hap2.p_ctg.fa


# get stats

/nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
in=dd_as111_assembly.hic.p_ctg.fa \
> dd_as111_assembly.hic.p_ctg.stats.txt

/nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
in=dd_as111_assembly.hic.hap1.p_ctg.fa \
> dd_as111_assembly.hic.hap1.p_ctg.stats.txt
```

## 7. BUSCO
Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/04_busco`


1. Link fasta file from primary assembly
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm/dd_as111_assembly.hic.p_ctg.fa .
```

2. Conda install BUSCO
```
conda create -n busco -c bioconda busco
```


3. Run BUSCO with 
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
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"

conda activate busco

busco \
        -i dd_as111_assembly.hic.p_ctg.fa \
        -m genome \
        -l sordariomycetes_odb10 \
        -c 40 \
        --out dd_as111_assembly.hic.p_ctg.BUSCO
```
    ---------------------------------------------------
    |Results from dataset sordariomycetes_odb10        |
    ---------------------------------------------------
    |C:92.3%[S:92.0%,D:0.3%],F:1.9%,M:5.8%,n:3817      |
    |3520    Complete BUSCOs (C)         	       |
    |3510    Complete and single-copy BUSCOs (S)       |
    |10    Complete and duplicated BUSCOs (D)          |
    |71    Fragmented BUSCOs (F)                       |
    |226    Missing BUSCOs (M)                         |
    |3817    Total BUSCO groups searched               |
    ---------------------------------------------------

## 8. Removing mitochondrial sequences
Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/05_remove_mitochondria`

1. Download the most related and complete mitochondrial genome from NCBI. As of 2/24/2024, the closest one to Discula destructiva is [Chrysoporthe puriensis isolate CMW54409 (GenBank: CP064901.1)](https://www.ncbi.nlm.nih.gov/nuccore/CP064901.1).

2. Link the primary assembly
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm/dd_as111_assembly.hic.p_ctg.fa .
```

3. Conda install minimap
```
conda create -n minimap -c bioconda minimap
```

4. Use minimap2 to align to the primary genome assembly to the mitochondrial assembly and remove mitochondrial derived sequences
```
nano run_minimap2mito.qsh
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

mitochondrial_genome=(Chrysoporthe_puriensis_mito.fasta)
primary_in=(dd_as111_assembly.hic.p_ctg.fa)
primary_mt_out=$(basename $primary_in | sed 's/.fa/.mt_alignments.paf/')

# Mitochondrial alignments
minimap2 \
        -t 10 \
        -x asm5 \
        $primary_in \
        $mitochondrial_genomee \
        > $primary_mt_out
```

```
sbatch run_minimap2mito.qsh
```

5. Use Meg's python script to pull out contigs with >90% coverage from the PAF alignments

Conda install python and pandas
```
conda -n python -c bioconda python=3.9
conda activate python
conda install pandas
```

```
nano run_find_scaffolds_by_paf_coverage.qsh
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
conda activate python

python3 find_scaffolds_by_paf_coverage.py dd_as111_assembly.hic.p_ctg.mt_alignments.paf > dd_as111_assembly.hic.p_ctg.mt_list.txt
```

Nothing was being pulled out, and I think it's because I have low coverage so the script isn't working how it should. I'm going to stop here with pulling the mitochondrial sequences and maybe try another reference too just to make sure. I'm moving onto Juicer for now.


## 9. Juicer