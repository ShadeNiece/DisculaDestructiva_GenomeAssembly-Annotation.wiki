## Hi-C
* Data produced by Phase Genomics, received 12/15/2023
* File: 23ddas111_1327065_S3HiC_R1.fastq.gz
* File: 23ddas111_1327065_S3HiC_R2.fastq.gz
* Locations of stored raw Hi-C data:

> * Centaur directory: `/pickett_centaur/project/lwy647/discula_genome_assembly/raw_data/Hi-C/results/23ddas111_1327064/Hi-C`
> * ISAAC-NG directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hic_raw`
> * Google Drive Backup: [lwy647@vols.utk.edu](mailto:lwy647@vols.utk.edu) `My Drive/Shade Niece_Grad School/MS_Discula_Destructiva_Project/Bioinformatics Data Analyses/Discula_raw_data/Discula_raw/Hi-C`
> * Sarah's external hard drive
* Note: When you receive your Hi-C data from Phase, you will receive information pertaining to your user ID, the .PAM file, and how to remotely access their server for actually downloading the data.


***

1. Download the .PAM file from the email to your local drive.

2. On the server of your choice, make and go into the directory where you want to download your Hi-C data before copying .PEM file from local drive.
```
mkdir cd /pickett_centaur/project/lwy647/discula_genome_assembly/raw_data/Hi-C
cd /pickett_centaur/project/lwy647/discula_genome_assembly/raw_data/Hi-C
```

3. In your local drive, secure copy the .PEM file to your desired server directory.
```
scp lwy647volsutkedu.PEM 'lwy647@centaur.ag.utk.edu:/pickett_centaur/project/lwy647/discula_genome_assembly/raw_data/Hi-C'
```

4. Change the file permissions on the key, so it can be used to log into Phase's server securely.
```
chmod 400 <file>.pem
```

5. Retrieve data. The command after the `@` may change so double check your specific one.
```
sftp -i lwy647volsutkedu.PEM lwy647volsutkedu@s-2862c69c8b084e5cb.server.transfer.us-west-2.amazonaws.com
```
* You should see the following prompts verifying download
```
The authenticity of host 's-2862c69c8b084e5cb.server.transfer.us-west-2.amazonaws.com (44.230.66.148)' can't be established.
RSA key fingerprint is SHA256:Brw8i0Ep1koCcCk6s0H8ClE972cqdzLYUd9Cm881VrQ.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 's-2862c69c8b084e5cb.server.transfer.us-west-2.amazonaws.com,44.230.66.148' (RSA) to the list of known hosts.
Connected to s-2862c69c8b084e5cb.server.transfer.us-west-2.amazonaws.com.
sftp> ls
results  
sftp> get -r results
```

```
Fetching /results/ to results
Retrieving /results
Retrieving /results/23ddas111_1327064
Retrieving /results/23ddas111_1327064/Hi-C
/results/23ddas111_1327064/Hi-C/23ddas111_1327065_S3HiC_R1.fastq.gz                 100% 3673MB  10.9MB/s   05:37    
/results/23ddas111_1327064/Hi-C/23ddas111_1327065_S3HiC_R1_fastqc.html              100%  239KB 431.3KB/s   00:00    
/results/23ddas111_1327064/Hi-C/23ddas111_1327065_S3HiC_R2.fastq.gz                 100% 3708MB  11.0MB/s   05:36    
/results/23ddas111_1327064/Hi-C/23ddas111_1327065_S3HiC_R2_fastqc.html              100%  240KB 421.9KB/s   00:00    
/results/23ddas111_1327064/Hi-C/23ddas111_1327065_hic_qc_qc_report.pdf              100%  191KB 409.2KB/s   00:00    
sftp> 
```

Log out of the server by typing `bye`

***


## HiFi
* Data produced by the University of Washington, received 2/23/2024 & 5/6/2024
* Data was transferred using Globus
* Locations of stored raw HiFi data:

> * ISAAC-NG directory:-1st round of HiFi (Feb 2024): `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw/23_DD_AS1112.SN/r84046_20240216_212323_1_B01/hifi_reads`
> * ISAAC-NG directory-2nd round of HiFi (May 2024): `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw/HiFiRun_Improved_May2024/Discula_ps.SN.HFSS/r84046_20240503_231430_1_C01/hifi_reads`
> * Google Drive Backup: [lwy647@vols.utk.edu](mailto:lwy647@vols.utk.edu) `My Drive/Shade Niece_Grad School/MS_Discula_Destructiva_Project/Bioinformatics Data Analyses/Discula_raw_data/Discula_raw/HiFi/`
> * Sarah's external hard drive