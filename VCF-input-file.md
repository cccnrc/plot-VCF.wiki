`plotVCF` is designed to work on [VCF files](https://en.wikipedia.org/wiki/Variant_Call_Format). This is a specific format of file that currently represents the standard for storing gene sequence variations. You can find a lot of [online documentation](https://gatk.broadinstitute.org/hc/en-us/articles/360035531692-VCF-Variant-Call-Format) about how a VCF file should be formatted (header, body, etc.)

Please ensure that the VCF file you want to run `plotVCF` on is consistent with standard VCF format requirements. Otherwise, the software will likely to fail :cry: 

You can use both `.vcf` and [bgzipped](http://www.htslib.org/doc/bgzip.html) `.vcf.gz` files, `plotVCF` handles both!