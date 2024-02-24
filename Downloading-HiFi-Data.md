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
1. Link raw bam to current directory
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw/23_DD_AS1112.SN/r84046_20240216_212323_1_B01/hifi_reads/m84046_240216_233301_s2.hifi_reads.unassigned.bam .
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