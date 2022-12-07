`plotVCF` was developed based on Human genome. Thus, in case you are analyzing Human data in `hg19` or `hg38` assembly (take a look at [here](https://en.wikipedia.org/wiki/Reference_genome#Human_reference_genome) if you have no idea of what are we talking about), you do not need to pass any [FASTA file](https://en.wikipedia.org/wiki/FASTA_format), as `plotVCF` already known genome coordinates. Default `plotVCF` assembly is Human `hg38`

On the other side, if you wish to use `plotVCF` with a different species or assembly, you need a [FASTA file](https://en.wikipedia.org/wiki/FASTA_format) to let the software know chromosome boundaries etc.

You need to use the same FASTA format on which your VCF was aligned to. If you are not sure, you should find this information in your [VCF header](https://samtools.github.io/hts-specs/VCFv4.2.pdf)

**Important**: make sure the chromosome names in your FASTA file _**exactly match**_ chromosome names in your VCF file! (e.g. you can find VCF with `chr1` name format while FASTA may have `1` name format, or reversal. Those VCF and FASTA chromosome names _**must exactly match**_!)