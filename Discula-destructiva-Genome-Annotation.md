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

<details><summary> 02. RepeatMasker (version 4.1.3) </summary>
<p>

Working Directory: `/pickett_sphinx/projects/lwy647/DisculaDestructiva_Annotation/02_RepeatMasker`

I tried to install RepeatMasker on Isaac, and I eventually gave up due to how long it was taking to troubleshoot. Also, conda install is not recommended by developers (things get left out of the install), and there are a bunch of dependencies so I just used Sphinx. The below is everything I initially tried on Isaac before moving to Sphinx-just keeping here in case it's needed in the future.
```
## Download and Unpack RepeatMasker
cd /lustre/isaac/proj/UTK0032/sniece/software
mkdir RepeatMasker
cd RepeatMasker
wget https://www.repeatmasker.org/RepeatMasker/RepeatMasker-4.1.6.tar.gz
tar -xzvf RepeatMasker-4.1.6.tar.gz

## Download and Install TRF
# do the following within the RepeatMasker directory
mkdir trf
cd trf
wget https://github.com/Benson-Genomics-Lab/TRF/archive/refs/tags/v4.09.1.tar.gz
tar -xzvf v4.09.1.tar.gz

## Download RMBlast search engine
cd /lustre/isaac/proj/UTK0032/sniece/software/RepeatMasker/RepeatMasker
wget https://www.repeatmasker.org/rmblast/rmblast-2.14.1+-x64-linux.tar.gz
tar -xzvf rmblast-2.14.1+-x64-linux.tar.gz

## Download the complete DFAM database
# https://www.dfam.org/releases/Dfam_3.8/families/FamDB/README.txt has more info on which specific family db you should download based on your organism. I work with a fungus, so I'm downloading partition 0.
cd /lustre/isaac/proj/UTK0032/sniece/software/RepeatMasker/RepeatMasker/Libraries
wget https://www.dfam.org/releases/Dfam_3.8/families/FamDB/dfam38_full.0.h5.gz
mv dfam38_full.0.h5.gz famdb/
gunzip dfam38_full.0.h5.gz

## Download the RepBase RepeatMasker Edition
# This seems to be a paid subscription, but we have the `RMRB.fasta` on pickett_shared, so I just secure copied that to my Isaac directory.
# In Sphinx: 
cd /pickett_shared/software/RepeatMasker/Libraries
scp *RMRB* 'lwy647@login.isaac.utk.edu:/lustre/isaac/proj/UTK0032/sniece/software/RepeatMasker/RepeatMasker/Libraries'

## Configure RepeatMasker
cd /lustre/isaac/proj/UTK0032/sniece/software/RepeatMasker/RepeatMasker
perl ./configure
```

1. Pull out all the fungi sequences from the dfam library. Per [Trinity's documentation](https://github.com/statonlab/StatonLabDocs/wiki/Dogwood-App-Spring-v.-1.0.0-Genome-Annotation), Meg made a script to do this for White Oak on Sphinx. I'm just going to copy the entire RepeatMasker folder in pickett_shared to my own software directory in pickett_sphinx and run the command to get the fungi sequences instead of the eudicotyledons.
```
# In Sphinx
cd /pickett_sphinx/projects/lwy647/software
cp -r /pickett_shared/software/RepeatMasker .
cd RepeatMasker/Libraries
python3 ../famdb.py -i Dfam.h5 families --format fasta_name --include-class-in-name --ancestors --descendants 'fungi' > fungi-rm.fa
ls -lh #to make sure the file isn't empty
scp fungi-rm.fa 'lwy647@login.isaac.utk.edu:/lustre/isaac/proj/UTK0032/sniece/software/RepeatMasker/RepeatMasker/Libraries'
```

2. Merge all the repeat libraries
```
cd /pickett_sphinx/projects/lwy647/DisculaDestructiva_Annotation/02_RepeatMasker
```
```
nano 01_merge_repeat_libs.sh
```
```
cat /pickett_sphinx/projects/lwy647/software/RepeatMasker/Libraries/fungi-rm.fa /pickett_shared/software/RepeatMasker/Libraries/RMRB.fasta ./discula-families.fa > discula_totalRepeatLib.fa
```

3. Link the genome assembly from Isaac
```
## In Isaac
cd /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_Annotation
scp dd_as111_100x_final_nu_final_mt_combined.fasta 'lwy647@sphinx.ag.utk.edu:/pickett_sphinx/projects/lwy647/DisculaDestructiva_Annotation'
```

4. Run RepeatMasker to soft mask the genome
```
nano 02_run_repeatmasker.qsh
```
```
/pickett_shared/software/RepeatMasker/RepeatMasker \
        -lib discula_totalRepeatLib.fa \
        -e rmblast \
        -pa 4 \
        -nolow \
        -xsmall \
        -gff \
        ../dd_as111_100x_final_nu_final_mt_combined.fasta \
        >& dd_1.0.0_RMasker.out
```
```
screen -S RepeatMasker
```
```
bash 02_run_repeatmasker.qsh
```

5. Get stats on % of genome that was masked
```
cp /home/lwy647/scripts/calcPercentMasked_Chr-vs-Scaff.py /pickett_sphinx/projects/lwy647/DisculaDestructiva_Annotation/02_RepeatMasker
```
```
nano 03_calcPercentMasked_Chr-vs-Scaff.sh
```
```
python calcPercentMasked_Chr-vs-Scaff.py dd_as111_100x_final_nu_final_mt_combined.fasta.masked
```

Results:
```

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