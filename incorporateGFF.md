### Creating a fasta file with the sequences derived from a GFF File

Here is an example of using a GFF file from cufflinks. You need to provide a fasta file (not a directory setup that is 1-file per chromosome, but a fasta file that has all chromosomes present in the GFF).

>python incorporateGFF -f /home/chris/ref/human/hg19.fa --gff /home/chris/transcripts_subset.gtf --cufflinks

This will output a fasta file that is derived from the cufflinks file.

### Creating a fasta file with the sequences derived from a GFF File and including variants

We may also want to customize this with variants specific to this sample, called by a vcf file. We can do that with this:

>python incorproateGFF -f /home/chris/ref/human/hg19.fa --gff /home/chris/transcripts_subset.gtf --cufflinks --vcf /home/chris/incorporate_gff_test_vcf.vcf --append-chromosome --individual 3 --dels --ins --splice-partial --heterozygous

The --vcf means we are loading a vcf, obviously. This vcf is formatted without the leading 'chr' in its chromosome field so we include the --append-chromosome argument for the vcf file. This VCF file also has 3 samples, and we are specifying to include variants only from the third individual. We are also incorporating all variant types: snps (by default), deletions, and insertions; whether hetero or homozygous. The last argument --splice-partial deals with variants spanning exon boundaries. This means that if we encounter such an exon, we are to only change the nucleotides that are exonic (as in, we aren't checking to see if splicing will still happen). If we do not include this argument, variants spanning an exon boundary will be ignored.

The output from this can be fed into [[fastadigest]] to make a protein database for mass spec searching of variants.