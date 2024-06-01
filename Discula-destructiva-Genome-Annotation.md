## Background
* Annotation will be ran using the genome assembly that has the mitochondrial contig added to the end of the nuclear assembly:
`/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/13_final_assembly_stats_postgapclosing/dd_as111_100x_final_nu_final_mt_combined.fasta`

<details><summary> 01. RepeatModeler (version 2.0.5)</summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_Annotation/01_repeatmodeler`

Documentation: [https://github.com/Dfam-consortium/RepeatModeler](https://github.com/Dfam-consortium/RepeatModeler)
1. Conda install RepeatModeler
```
conda create -n repeatmodeler -c conda-forge -c bioconda repeatmodeler
conda activate repeatmodeler
```

2. Link the assembly fasta
```
ln -s /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/13_final_assembly_stats_postgapclosing/dd_as111_100x_final_nu_final_mt_combined.fasta .
```

3. Create a database for RepeatModeler
```
nano 01_make_database.qsh
```
```
#!/bin/bash
#SBATCH --job-name=rm_make_database
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=5:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate repeatmodeler

BuildDatabase \
        -name discula \
        ../dd_as111_100x_final_nu_final_mt_combined.fasta
```
* `-name`: whatever you want to name the database that you're creating
```
sbatch 01_make_database.qsh
```

4. Run RepeatModeler
```
nano 02_run_repeatmodeler.qsh
```
```
#!/bin/bash
#SBATCH --job-name=rm_make_database
#SBATCH --nodes=1
#SBATCH --ntasks=50
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate repeatmodeler

RepeatModeler \
        -database discula \
        -threads 50 \
        -LTRStruct \
        >& run.out
```
```
sbatch 02_run_repeatmodeler.qsh
```
* `LTRStruct`: the LTR structural discovery pipeline ( LTR_Harvest and
        LTR_retreiver ) gets combined with results from the RepeatScout/RECON
        pipeline. (this was in the RepeatModeler documentation, so I'm trying this)
* `families.fa` file: Consensus sequences for each family identified.
* `families.stk` file: Seed alignments for each family identified.
* `rmod.log`: Execution log.  Useful for reproducing results.

5. Get stats
```
nano 03_stats.qsh
```
```
# Step 1: Extract sequence names from the FASTA file
grep "^>" discula-families.fa | awk '{print substr($0, 2)}' > repeat_names.txt

# Step 2: Extract repeat IDs and count occurrences
awk 'BEGIN {FS = "#"} {print $2}' repeat_names.txt | awk '{a[$1]++} END {for(k in a) {print k, a[k]}}' > repeat_counts.txt
```
```
bash 03_stats.qsh
```


</details>
</p>

<details><summary> 02. RepeatMasker (version 4.1.5) </summary>
<p>

1. Install RepeatMasker (Conda install not recommended by developers)
```
# Download and Unpack RepeatMasker
cd /lustre/isaac/proj/UTK0032/sniece/software
mkdir RepeatMasker
cd RepeatMasker
wget https://www.repeatmasker.org/RepeatMasker/RepeatMasker-4.1.6.tar.gz
tar -xzvf RepeatMasker-4.1.6.tar.gz

# Download and Install TRF
# do the following within the RepeatMasker directory
mkdir trf
cd trf
wget https://github.com/Benson-Genomics-Lab/TRF/archive/refs/tags/v4.09.1.tar.gz
tar -xzvf v4.09.1.tar.gz

# Download RMBlast search engine


# Download the complete DFAM database
# https://www.dfam.org/releases/Dfam_3.8/families/FamDB/README.txt has more info on which specific family db you should download based on your organism. I work with a fungus, so I'm downloading partition 0.
cd /lustre/isaac/proj/UTK0032/sniece/software/RepeatMasker/RepeatMasker/Libraries
wget https://www.dfam.org/releases/Dfam_3.8/families/FamDB/dfam38_full.0.h5.gz
mv dfam38_full.0.h5.gz famdb/
gunzip dfam38_full.0.h5.gz

# Download the RepBase RepeatMasker Edition
# This seems to be a paid subscription, but we have the `RMRB.fasta` on pickett_shared, so I just secure copied that to my Isaac directory.
# In Sphinx: 
cd /pickett_shared/software/RepeatMasker/Libraries
scp *RMRB* 'lwy647@login.isaac.utk.edu:/lustre/isaac/proj/UTK0032/sniece/software/RepeatMasker/RepeatMasker/Libraries'

# Configure RepeatMasker
cd /lustre/isaac/proj/UTK0032/sniece/software/RepeatMasker
perl ./configure
```

Pull out all the fungi seas from the dam library. Per Trinity's documentation, Meg made a script to do this for White Oak on Sphinx. I'm just going to copy the python script to my Libraries directory in Isaac.
```
# In Sphinx
cd /pickett_shared/software/RepeatMasker
scp famdb.py 'lwy647@login.isaac.utk.edu:/lustre/isaac/proj/UTK0032/sniece/software/RepeatMasker/RepeatMasker/Libraries/famdb'

# In Isaac
python3 famdb.py -i dfam38_full.0.h5 families --format fasta_name --include-class-in-name --ancestors --descendants 'fungi' > fungi-rm.fa
```

2. Merge all the repeat libraries
```
cat <RepeatMasker/Libraries/*-rm.fa> <RepeatMasker/Libraries/RMRB.fasta> <path to your families.fa> > Discula_totalRepeatLib.fa
```

3. Run RepeatMasker
```
nano run_repeatmasker.qsh
```
```
#!/bin/bash
#SBATCH --job-name=repeatmasker
#SBATCH --nodes=1
#SBATCH --ntasks=50
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate repeatmasker

RepeatMasker \
        -lib Discula_totalRepeatLib.fa \
        -e rmblast \
        -pa 10 \
        -nolow \
        -xsmall \
        -gff \
        Redbud_Genome_Hap2.fasta \
        >& Redbud_1.0.0_RMasker.out
```
```
sbatch run_repeatmasker
```

</details>
</p>

<details><summary> 03. STAR </summary>
<p>

text

</details>
</p>

<details><summary> 04. BRAKER3 </summary>
<p>

text

</details>
</p>

<details><summary> 05. EnTAP </summary>
<p>

text

</details>
</p>