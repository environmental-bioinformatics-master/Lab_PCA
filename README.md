Visit the GH for vcf2pca:
https://github.com/hewm2008/VCF2PCACluster

Clone the repo.

Create a mamba environment to work in, and activate it:

```
mamba env create -f lab_popgen.yml
mamba activate lab_popgen
```

Create a symbolic link to the vcf file we'll be using:
`ln -s /vortexfs1/omics/env-bio/2025/collaboration/common_material/Rhithro_filtered_snps.vcf Rhithro_raw_snps`

Make the vcf2pca software executable and bring up the usage info:
```
cd VCF2PCACluster
chmod 755 -R bin/*
./bin/VCF2PCACluster  -h
```

Run vcf2pca on the *.vcf file provided, trying out multiple parameters. How does this change the genetic structure that you see? Remember that you must download figures to your personal computer to view them.
