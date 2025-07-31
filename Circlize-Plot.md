## Background
* Circlize plot generated for T2T genome assembly of _Discula destructiva_ isolate AS111. Plot used in Niece et al., 2025 PLOS Pathogens submission.
* Plotting: gc content, gene density, transposable element density
* Main Directory: `/lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_circlize_plot/plot_data_prep`

## Pipeline

<details><summary> 01. Generate GC content (1kb windows) </summary>
<p>

* Working Directory: `/lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_circlize_plot/plot_data_prep/gc_content`

1. Copy the nuclear genome assembly fasta for D. destructiva AS111 (I'm using the one that excluded the mitochondrial scaffold)
```
cp ../../../DisculaDestructiva_GenomeAssembly/analysis/15_final_genome_files/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta .
```

2. Create a file that contains chromosome names and the length of each.
```
nano chromosome_lengths.txt
```
```
scaffold_1	4387559
scaffold_2	5302169
scaffold_3	8889346
scaffold_4	7558258
scaffold_5	5940982
scaffold_6	5597275
scaffold_7	4418486
scaffold_8	4560544
```

3. Use bedtools to generate 1kb windows and calculate GC content.
```
nano 01_run_bedtools_gc_content.qsh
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

# Step 1: Create genome windows (1 kb) based on chromosome_lengths.txt
echo "Generating genome windows..."
bedtools makewindows -g chromosome_lengths.txt -w 1000 > genome_windows_1kb.bed

# Step 2: Calculate GC content for each window
echo "Calculating GC content..."
bedtools nuc -fi dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta -bed genome_windows_1kb.bed > gc_content_windows_1kb.txt

# Step 3: Extract only chromosome, start, end, and GC content
echo "Extracting relevant GC content..."
awk '{if (NR>1) printf "%s\t%s\t%s\t%.2f\n", $1, $2, $3, $5*100}' gc_content_windows_1kb.txt > gc_content_1kb.txt

echo "GC content calculation complete."
```
```
sbatch 01_run_bedtools_gc_content.qsh
```
* I renemaed "scaffold" to "Chromosome" in `gc_content_1kb.txt` so the final plot will say chromosome instead of scaffold. This new file is `gc_content_1kb_new.txt`.

</details>
</p>

<details><summary> 02. Generate gene density (1kb windows) </summary>
<p>

* Working Directory: `/lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_circlize_plot/plot_data_prep/gene_density`

1. Copy gff3 file from structural annotations (BRAKER3).
```
cp ../../../DisculaDestructiva_Annotation/04_BRAKER/braker_outputs/dd.gff3 .
```

2. Use bedtools to generate 1kb windows and calculate gene density.
```
nano 02_run_bedtools_gene_density.qsh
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

# Step 1: Create genome windows (1 kb) based on chromosome_lengths.txt
echo "Generating genome windows..."
bedtools makewindows -g chromosome_lengths.txt -w 1000 > genome_windows_1kb.bed

# Step 2: Create BED file for gene coordinates
echo "Creating BED file for gene coordinates..."
awk '$3 == "gene" {print $1"\t"$4"\t"$5}' dd.gff3 > gene_coordinates_1kb.bed

# Step 3: Calculate number of genes in each window
echo "Counting genes in each window..."
bedtools intersect -a genome_windows_1kb.bed -b gene_coordinates_1kb.bed -c > gene_density_1kb.bed

# Step 4: Get final gene density values (count/window size of 1kb)
echo "Getting final gene density values..."
awk '{printf "%s\t%s\t%s\t%.2f\n", $1, $2, $3, ($4/1000)*100}' gene_density_1kb.bed > gene_density_1kb.txt
```
```
sbatch 02_run_bedtools_gene_density.qsh
```
* I renemaed "scaffold" to "Chromosome" in `gene_density_1kb.txt` so the final plot will say Chromosome instead of scaffold. This new file is `gene_density_1kb_new.txt`.

</details>
</p>

<details><summary> 03. Generate transposable element density (1kb windows) </summary>
<p>

* Working Directory: `/lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_circlize_plot/plot_data_prep/te_density`

1. Copy gff3 file from repeat masking (RepeatMasker).
```
cp ../../../DisculaDestructiva_Annotation/02_RepeatMasker-in_sphinx/dd_as111_100x_final_nu_final_mt_combined.fasta.out.gff .
```

2. Use bedtools to generate 1kb windows and calculate transposable element density.
```
nano 03_run_bedtools_te_density.qsh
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

# Step 1: Create genome windows (1 kb) based on chromosome_lengths.txt
echo "Generating genome windows..."
bedtools makewindows -g chromosome_lengths.txt -w 1000 > genome_windows_1kb.bed

# Step 2: Create BED file for transposable elements (TEs)
echo "Creating BED file for transposable elements..."
awk '$3 == "dispersed_repeat" {print $1"\t"$4"\t"$5}' dd_as111_100x_final_nu_final_mt_combined.fasta.out.gff > te_coordinates_1kb.bed

# Step 3: Calculate TE density in each window
echo "Counting TEs in each window..."
bedtools intersect -a genome_windows_1kb.bed -b te_coordinates_1kb.bed -c > te_density_1kb.bed

# Step 4: Get final TE density values
echo "Getting final TE density values..."
awk '{printf "%s\t%s\t%s\t%.2f\n", $1, $2, $3, ($4/1000)*100}' te_density_1kb.bed > te_density_1kb.txt

echo "TE calculations complete!"
```
```
sbatch 03_run_bedtools_te_density.qsh
```
* I renemaed "scaffold" to "Chromosome" in `te_density_1kb.txt` so the final plot will say Chromosome instead of scaffold. This new file is `te_density_1kb_new.txt`.

</details>
</p>


<details><summary> 0####. Run Circlize (v0.4.16) in RStudio </summary>
<p>


</details>
</p>