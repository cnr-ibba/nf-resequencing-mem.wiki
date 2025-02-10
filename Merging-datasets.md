
# Merging different datasets of SNPs

The purpose of this guide is understand how to merge two distinct datasets of SNPs:
the main problem when merging different batches of SNPs from different run of
this pipeline or other variant calling process is that SNPs that are *private* to
a particular batch of samples will be absent in the other batches, and so when
merging this SNPs will have missing positions in the final gVCF file for every
sample in the other batches, making impossible to determine if the missing call
was due to a real absence of aligned sequences or if the SNP is equal to the
reference allele.

Using gVCF can solve the problem of merging SNPs from different calling analyses
because it stores sequencing information for both variant and non-variant positions.
This comprehensive representation ensures that all sites in the genome are accounted
for, reducing ambiguity about whether a missing call is due to the absence of
aligned sequences or if the SNP matches the reference allele. By compressing
contiguous non-variant regions into single blocks, gVCF maintains a compact format
while preserving essential information, making it easier to merge datasets without
losing critical data.

## Representing non variant sequences
