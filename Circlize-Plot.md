## Background
* Circlize plot generated for T2T genome assembly of _Discula destructiva_ isolate AS111. Plot used in Niece et al., 2025 PLOS Pathogens submission.
* Plotting: gc content, gene density, transposable element density
* Main Directory: `/lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_circlize_plot`

## Pipeline

<details><summary> 01. Generate GC content (1kb windows) </summary>
<p>

* Working Directory: `/lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_circlize_plot/plot_data_prep/gc_content`

1. Copy the nuclear genome assembly fasta for D. destructiva AS111 (I'm using the one that excluded the mitochondrial scaffold)
```
cp ../../../DisculaDestructiva_GenomeAssembly/analysis/15_final_genome_files/dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta .
```

2. Index genome fasta to get chromosome lengths
```
samtools faidx dd_as111_100x_assembly.hic.p_ctg_mt-filtered.post-proc.FINAL.tgsgapcloser.scaff_seqs.fasta
```

3. Create a file that contains chromosome names and the length of each (this will be the 2nd column of the `genome.fai` file you just made).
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

4. Use bedtools to generate 1kb windows and calculate GC content.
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

1. Copy gff3 file from structural annotations (BRAKER3) and copy the `chromosome_lengths.txt`.
```
cp ../../../DisculaDestructiva_Annotation/04_BRAKER/braker_outputs/dd.gff3 .
cp ../gc_content/chromosome_lengths.txt .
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

1. Copy gff3 file from repeat masking (RepeatMasker) and copy the `chromosome_lengths.txt`.
```
cp ../../../DisculaDestructiva_Annotation/02_RepeatMasker-in_sphinx/dd_as111_100x_final_nu_final_mt_combined.fasta.out.gff .
cp ../gc_content/chromosome_lengths.txt .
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


<details><summary> 04. Run Circlize (v0.4.16) in RStudio </summary>
<p>

* Copy of R script: `/lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_circlize_plot/circlize_plot.R`

```
#####################################
#####################################
## Install & load Circlize package ##
#####################################
#####################################
#install.packages("circlize")
library(circlize)
library(RColorBrewer)
library(ggplot2)
setwd("/Users/shadeniece/Desktop/Discula/circlize")


#################################################################################
#################################################################################
## 1. Load data (chromosome lengths, GC content, gene density, and TE density) ##
#################################################################################
#################################################################################
chr_info <- read.table("chromosome_lengths.txt", header = FALSE, col.names = c("chr", "length"))
chr_info$chr <- factor(chr_info$chr, levels = chr_info$chr)

gc_data <- read.table("gc_content_1kb_new.txt", header = FALSE, col.names = c("chr", "start", "end", "gc_percent"))

gene_density_data <- read.table("gene_density_1kb_new.txt", header = FALSE, col.names = c("chr", "start", "end", "gene_percent"))

te_density_data <- read.table("te_density_1kb_new.txt", header = FALSE, col.names = c("chr", "start", "end", "te_percent"))


#########################################
#########################################
## 2. Initialize the data for circlize ##
#########################################
#########################################
# Generate distinct colors for each chromosome:
chromosome_colors <- setNames(brewer.pal(n = nrow(chr_info), name = "Set3"), chr_info$chr)

# Open png device:
png("dd_as111_circlize_plot.png", width = 3000, height = 3000, res = 600)

# Initialize circlize plot:
circos.clear()
circos.initialize(factors = chr_info$chr,
                  xlim = cbind(rep(0, nrow(chr_info)), chr_info$length))

#############################################################
#############################################################
## 3. Add tracks into the circlize plot for each data type ##
#############################################################
#############################################################
## Track 1: Chromosome numbers and ticks ##
# Set spacing between circlize tracks
circos.par(track.margin = c(0.01, 0.05))  # inner and outer spacing between tracks

# a) Outer track: chromosome labels (outside)
circos.track(ylim = c(0, 1), track.height = 0.05, bg.border = NA, panel.fun = function(x, y) {
  current_chr <- get.cell.meta.data("sector.index")
  max_len <- get.cell.meta.data("xlim")[2]

  circos.text(x = max_len / 2, y = 1.2, labels = current_chr,
              facing = "outside", niceFacing = TRUE, cex = 0.8)
})

# b) Inner track: chromosome ticks and axis with colored backgrounds per chromosome
circos.track(ylim = c(0, 1),
             track.height = 0.1,
             bg.border = TRUE,
             bg.col = chromosome_colors,  # color by chromosome
             panel.fun = function(x, y) {
               max_len <- get.cell.meta.data("xlim")[2]

               major_ticks <- seq(0, max_len, by = 1000000)
               tick_labels <- paste0(major_ticks / 1e6, " Mb")
               tick_labels[1] <- ""

               circos.axis(h = "top",
                           major.at = major_ticks,
                           labels = tick_labels,
                           labels.cex = 0.5,
                           labels.facing = "inside",
                           labels.niceFacing = TRUE)
             })

## Track 2: GC content % histogram ##
circos.track(ylim = c(0, 100), track.height = 0.15, bg.border = TRUE,
             bg.col = "#eeeeee",        # optional gray background
             track.margin = c(0.01, 0.01),
             panel.fun = function(x, y) {
               current_chr <- get.cell.meta.data("sector.index")
               df <- gc_data[gc_data$chr == current_chr, ]

               if (nrow(df) > 0) {
                 circos.rect(xleft = df$start,
                             ybottom = 0,
                             xright = df$end,
                             ytop = df$gc_percent,
                             col = "#1f78b4",  # Blue bars
                             border = NA)      # no border lines
               }
             })

## Track 3: Gene density line plot ##
circos.track(ylim = c(0, 1), track.height = 0.1, bg.border = TRUE,
             bg.col = "#eeeeee",
             track.margin = c(0.01, 0),
             panel.fun = function(x, y) {
               current_chr <- get.cell.meta.data("sector.index")
               df <- gene_density_data[gene_density_data$chr == current_chr, ]
               if (nrow(df) > 0) {
                 midpoints <- (df$start + df$end) / 2
                 circos.lines(x = midpoints,
                              y = df$gene_percent,
                              col = "orange",
                              lwd = 1.5,
                              type = "l")
               }
             })

## Track 4: Transposable element density bar plot ##
circos.track(ylim = c(0, 1), track.height = 0.1, bg.border = TRUE,
             bg.col = "#eeeeee",
             track.margin = c(0, 0.01),
             panel.fun = function(x, y) {
               current_chr <- get.cell.meta.data("sector.index")
               df <- te_density_data[te_density_data$chr == current_chr, ]
               if (nrow(df) > 0) {
                 midpoints <- (df$start + df$end) / 2
                 circos.lines(x = midpoints,
                              y = df$te_percent,
                              col = "purple",
                              lwd = 1.5,
                              type = "l")
               }
             })
# Close device to write the file
dev.off()
```

**Here's my plot!**
<img width="800" height="500" alt="Figures(in-text)-7" src="https://github.com/user-attachments/assets/54f2c16c-b5a5-4ae1-a731-b0f6cae13a66" />



</details>
</p>