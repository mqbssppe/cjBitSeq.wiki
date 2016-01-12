Differential Transcript Usage (DTU) is a specific type of differential transcript expression. DTU refers to the event that the **relative within gene expression** of a transcript is changing between conditions. cjBitSeq works in a similar manner for the DTU problem, the main difference is that now the collapsed Gibbs algorithm is applied for each gene (consisting of at least two transcripts) instead of clusters of transcripts. Therefore, valid gene to transcript information should be also provided by the user at a pre-processing step in the form of gtf file.

# Usage

The pipeline of cjBitSeq for the problem of DTU consists of a pre-processing step of the annotation being used and the main call of the algorithm.  

## Annotation pre-processing step

Locate the file `prepareAnnotationForcjBitSeq.R` which is part of the cjBitSeq installation and run the following command from the terminal:

`R CMD BATCH '--args fastaFile gtfFile outputFile' prepareAnnotationForcjBitSeq.R`

where:

* `fastaFile`   : the full path to the fasta file used to map the reads and generate the `prob` files.
* `gtfFile`     : the full path to a valid gtf file for the specific annotation.
* `outputFile`  : output file containing the gene - transcript information for cjBitSeq.

It is to be noted that this step should be only ran once for a given annotation. Then for subsequent runs with different data but the same annotation, the same `outputFile` can be used at the main call of cjBitSeq. The fasta file should contain the transcript names at the header section before the transcript sequence the gtf file should contain an entry named 'gene_id' with the gene names and an entry named 'transcript_id' with the transcript names, as shown below.

### FASTA File header format example:
    >20 FBtr0300689 2L+ 7529-8116,8193-9484

### GTF file format example:
    2L    protein_coding  exon    7529    8116    .       +       .        gene_id "FBgn0031208"; transcript_id "FBtr0300689"; exon_number "1"; gene_name "CG11023"; gene_biotype "protein_coding"; transcript_name "CG11023-RB"; exon_id "FBgn0031208:1";

    2L    protein_coding  CDS     7680    8116    .       +       0        gene_id "FBgn0031208"; transcript_id "FBtr0300689"; exon_number "1"; gene_name "CG11023"; gene_biotype "protein_coding"; transcript_name "CG11023-RB"; protein_id "FBpp0289913";

    2L    protein_coding  start_codon     7680    7682    .       +       0        gene_id "FBgn0031208"; transcript_id "FBtr0300689"; exon_number "1"; gene_name "CG11023"; gene_biotype "protein_coding"; transcript_name "CG11023-RB";

    2L    protein_coding  exon    8193    9484    .       +       .        gene_id "FBgn0031208"; transcript_id "FBtr0300689"; exon_number "2"; gene_name "CG11023"; gene_biotype "protein_coding"; transcript_name "CG11023-RB"; exon_id "FBgn0031208:3";

    2L    protein_coding  CDS     8193    8607    .       +       1        gene_id "FBgn0031208"; transcript_id "FBtr0300689"; exon_number "2"; gene_name "CG11023"; gene_biotype "protein_coding"; transcript_name "CG11023-RB"; protein_id "FBpp0289913";

    2L    protein_coding  stop_codon      8608    8610    .       +       0        gene_id "FBgn0031208"; transcript_id "FBtr0300689"; exon_number "2"; gene_name "CG11023"; gene_biotype "protein_coding"; transcript_name "CG11023-RB";

## Running the algorithm