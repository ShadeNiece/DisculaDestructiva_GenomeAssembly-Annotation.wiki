## Background
* Circos plot generated for T2T genome assembly of _Discula destructiva_ isolate AS111. Plot used in PLOS Pathogens submission 2025.
* This is my documentation for how I created my Circos plot because Circos is quite extensive.

## Pipeline

<details><summary> 01. Set up Circos files and directories </summary>
<p>

Working Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/circos_plot`

1. Conda install Circos.
```
conda create -n circos -c bioconda circos
```

2. Make a circos directory then make the subdirectories.
```
mkdir circos_plot
cd circos_plot
mkdir data etc images
```

3. Determine what you want to plot.
* I want to plot my chromosomes, gc content, gene density, and transposable element density, so I will need to make these files: `karyotype.txt`, `gc_content.txt`, `gene_density.txt`, `te_density.txt`, respectively. It appears that you can pretty much add whatever you want, so feel free to modify if you need more or less.

```
touch karyotype.txt gc_content.txt gene_density.txt te_density.txt
```

</details>
</p>


<details><summary> 02. Make karyotype file </summary>
<p>

* Working Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/circos_plot/data`
* To plot your chromosomes, you will need to have the chromosome coordinates (start and end bp) in a tab-separated format within the `karyotype.txt` file.

```
nano karyotype.txt
```
```
chr - scaffold_1 scaffold_1 0 4387558 Chr1 grey
chr - scaffold_2 scaffold_2 4456448 9758616 Chr2 grey
chr - scaffold_3 scaffold_3 9961472 18850817 Chr3 grey
chr - scaffold_4 scaffold_4 18874368 26432625 Chr4 grey
chr - scaffold_5 scaffold_5 26476544 32417525 Chr5 grey
chr - scaffold_6 scaffold_6 32505856 38103130 Chr6 grey
chr - scaffold_7 scaffold_7 38273024 42691509 Chr7 grey
chr - scaffold_8 scaffold_8 42729472 47290015 Chr8 grey
```
* If you have an indexed genome, you should be able to get the coordinates that way. I got my chromosome coordinates from my indexed genome that was used during STAR mapping for genome annotation.
* Format: 
`chr - <id> <label> <start> <end> <display_label> <color>`

</details>
</p>

<details><summary> 03. Make gc content file </summary>
<p>

* Working Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/circos_plot/data`
* To plot gc content, you will need to have the gc content ratios in a tab-separated format within the `gc_content.txt` file. I'll be using bedtools.

1. Install bedtools.
```
conda create -n bedtools -c bioconda bedtools
```

2. Copy the genome fasta to current directory.
```
cp ../../15_final_genome_files/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta 
```

3. Make `genome.txt` file to use as input for bedtools windows.
```
nano genome.txt
```
```
Chr1    4387559
Chr2    5302169
Chr3    8889346
Chr4    7558258
Chr5    5940982
Chr6    5597275
Chr7    4418486
Chr8    4560544
```
* This is just the length of each chromosome. I just did this by subtracting the end and start of each chromosome from the `karyotype.txt` file.

4. Run bedtools.
```
nano run_bedtools_gc_content.qsh
```
```
#!/bin/bash
#SBATCH --job-name=bedtools
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=03:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate bedtools

# Step 1: Create genome windows (10 kb) based on genome.txt
echo "Generating genome windows..."
bedtools makewindows -g genome.txt -w 10000 > genome_windows.bed

# Step 2: Calculate GC content for each window
echo "Calculating GC content..."
bedtools nuc -fi dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta -bed genome_windows.bed > gc_content_windows.txt

# Step 3: Extract only chromosome, start, end, and GC content (column 10)
echo "Extracting relevant GC content..."
awk '{if (NR>1) print $1, $2, $3, $10}' gc_content_windows.txt > gc_content.txt

echo "GC content calculation complete."
```
```
sbatch run_bedtools_gc_content.qsh
```

</details>
</p>












Create a database for RepeatModeler
```
nano 01_.qsh
```
```
#!/bin/bash
#SBATCH --job-name=circos
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=100G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=03:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate circos
```