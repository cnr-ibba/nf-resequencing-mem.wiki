
# Running nf-resequencing-mem

## Normalizing VCF files

VCF normalization refers to the process of simplifying and standardizing complex alleles represented in a VCF file. This involves reducing intricate alleles into simpler forms using pairwise alignment techniques, specifically with tools like [vcfwave](https://github.com/vcflib/vcflib/blob/master/doc/vcfwave.md), which utilizes the fast bi-wavefront aligner (WFA).

The main goals of VCF normalization are to:
- Breakdown complex overlapping and nested variants into more straightforward representations.
- Improve the accuracy of variant calls by eliminating false positives.
- Enhance the clarity and usability of the output VCF records.

Consider the following example of a VCF file before normalization:

```text
I	140142	.	A	G	114.131	.	AB=0.6;...;TYPE=snp
I	140154	.	GGAAAAGATC	AGAGAAAACT	50.5592	.	AB=0.333333;...;TYPE=complex
I	140169	.	C	T	85.3288	.	AB=0.333333;...;TYPE=snp
```

The *complex* allele in the second record is broken down into separate record after normalization:

```text
I	140142	.	A	G	114.131	.	AB=0.6;...;TYPE=snp;
I	140154	._1	G	A	51	.	AB=0.333333;...;TYPE=snp;
I	140157	._2	A	G	51	.	AB=0.333333;...;TYPE=snp;
I	140160	._3	G	A	51	.	AB=0.333333;...;TYPE=snp;
I	140162	._4	TC	CT	51	.	AB=0.333333;...;TYPE=mnp;
I	140169	.	C	T	85	.	AB=0.333333;...;TYPE=snp;
```

The normalization workflow in `nf-resequencing-mem` is represented as follows:

![Normalization Workflow](img/dag-NORMALIZE_VCF.svg)

First there's a step performed by `vcfwave` to normalize the VCF file (which replaces the `vcfallelicprimitives` tool used in previous versions of `freebayes`). The output of this step is then [sorted](https://samtools.github.io/bcftools/bcftools.html#sort) using `bcftools` to ensure that the VCF file is in the correct order for downstream processing. Then there's [another normalization](https://samtools.github.io/bcftools/bcftools.html#norm) step performed by `bcftools` in order to ensure that *alternate* and *reference* are consistent with the reference genome. Finally the VCF is enriched with additional information using `bcftools` [fill-tags](https://samtools.github.io/bcftools/howtos/plugin.fill-tags.html) plugin. All those steps are performed by *chromosomes* in parallel with `nf-resequencing-mem` and then joined in a unique file which is the final output of this pipeline.

## Running normalization only

Is it possible to skip all the `nf-resequencing-mem` pipeline steps and run only the *normalization* workflow. The input parameters with the CLI or with the params file changes a little bit: the `--normalization_only` flag tells the pipeline to execute
only the `normalize_vcf` workflow, bypassing all the other steps like *trimming, alignment and variant calling*. The `--input_vcf` and `--input_tbi` parameters are used to specify the input VCF file and its index, respectively. Finally the `--genome_fasta`
parameter is used to specify the reference genome to be used in the normalization process. Here's a little example of the JSON file that can be provided to run
the normalization workflow only:

```json
{
    "normalization_only": true,
    "input_vcf": "path/to/input.vcf",
    "input_tbi": "path/to/input.vcf.tbi",
    "genome_fasta": "path/to/genome.fasta",
    "outdir": "path/to/output"
}
```

Options like `--outdir` are required to specify the output directory where the normalized VCF file will be saved, like the normal execution of the pipeline.
