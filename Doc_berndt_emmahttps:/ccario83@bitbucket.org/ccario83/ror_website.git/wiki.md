Berndt EMMA
---

Berndt EMMA, lib/EMMA/BerndtEmma.py, is a python wrapper script that takes care of the following tasks:  

1) Manages Genotype files
2) Generates Phenotype files in formats suitable for each EMMA algorithm
3) Runs EMMA algorithms
4) Parses Results 
  
  
---
## Managing Genotype files ##
The raw SNP datasets downloaded from the Internet have allele calls encoded using various methods. 
```
#!python
def generate_genotype_files(self, snp_set, outdir=None)
  ...
end
```