Berndt EMMA
---

Berndt EMMA, lib/EMMA/BerndtEmma.py, is a python wrapper script that takes care of the following tasks:  

1) Manages Genotype files  
2) Generates Phenotype files in formats suitable for each EMMA algorithm  
3) Runs EMMA algorithms  
4) Parses Results  
  
It is run in Rails from the UWF Worker. More thorough documentation can be found in the BerndtEMMA [prezi](prezis.md).
  
---
## Managing Genotype files ##
The raw SNP datasets downloaded from the Internet have allele calls encoded using various methods. This function will parse these datasets into formats expected by EMMA, EMMAX. GEMMA genotype files should be processed by hand using plink (see GEMMA documentation). This function only needs to be called once per dataset, which can be 132K, 4M, 12M, or 65M.
 
```
#!python
def generate_genotype_files(self, snp_set, outdir=None)
    ''' 
        Function to parse the genotype files for both EMMA and EMMAX (no time difference to do both vs. just one). 
        
        Arguments:
            snp_set:            132K, 4M, 65M, 12M, etc... -- needed to know how to parse the raw SNP files
            
        Returns:
            snpID is reformed to be '[ID]-[chr]-[pos]' for parsing of emmax output.
            [snp_set]_for_emma.tab - row labels are snpIDs, column labels are Strain names. '1' for homozygous relative to reference allele, .5 for heterozygous, and 0 for homozygous alternative allele, NA for unknown
            [snp_set]_for_emmax.tped - tped format, no headers. Each row is: [chr]  [snpID]    0   [pos] {strain: [ allele1 genotype ('2' for ref allele, '1' for alternative allele, '0' for unknown), allele2 genotype]} 
            
        NOTE:
            The 65M dataset requires a bit of preprocessing:
             1) Download the file: ftp://ftp-mouse.sanger.ac.uk/current_snps/20111102-snps-all.vcf.gz 
                and the corresponding annotation: ftp://ftp-mouse.sanger.ac.uk/current_snps/20111102-snps-all.annotated.vcf.gz
             2) Install tabix from here: http://packages.ubuntu.com/oneiric/amd64/tabix/download
             3) Install vcftools from here: http://vcftools.sourceforge.net/
             4) Either download the tabix file, or generate it with tabix -p vcf file.vcf.gz
             5) Convert the file to the newer format if needed: zcat file.vcf.gz | vcf-convert -r reference.fa > file_v4.vcf
             6) Convert to a tab delimited file: zcat file.vcf.gz | vcf-to-tab > out.tab
    '''
  ...
end
```
  
  
---
## Generating Phenotype Files ##
Phenotype files that are uploaded to the server are already in a format that EMMA likes. EMMAX and GEMMA expect different formats, however. There is also the non-trivial issue of matching strains between phenotype and genotype files. Several functions are used to handle phenotype files. The first simply loads the file into memory and validates the format of the file:

```
#!python 
def load_phenotypes(self, infile):
    ''' 
        Function load and verify the phenotype file
        
        Arguments:
            infile: The file to open. Should be in UCLA EMMA format with only one phenotype column. Columns are: 'Strain', 'Animal_Id','Sex' and one phenotype identifier
            Animal Id's should be unique
            Sex should be Male, Female, or NA if sex doesn't matter (case-insensitive)
            Phenotype values should be numbers
            Can have multiple animals per strain; Phenotypes of animals from the same strain are averaged together
        
        Returns:
            self.raw_phenos now contains raw phenotype information mapping (a list of dicts mapping column header to value).
            [ {'Strain':'BALB/CJ', 'Animal_Id':'7', 'Sex':'Female', 'CLSM34_SM_ln':2.432}, .... ]
    '''
 ...
end
```

The next function takes care of the phenotype processing, and uses two helper functions to match strain names between the genotype/phenotype files:

```
#!python
def process_phenotypes(self, snp_set, sex_subset='NA'):
    ''' 
        Function to parse the phenotype files, filter by sex, and average multiple animal values. 
        
        Arguments:
            snp_set:    132K, 4M, 65M, 12M, etc... -- needed to pull out the proper strain information 
            sex_subset: 'Male', 'Female', or 'NA' if sex doesn't matter (default)
        
        Returns:
            self.processed_phenotypes now contains the processed phenotype information for the selected SNP set (similar structure as self.raw_phenotypes)
            self.geno_strains now contains a list of official names corresponding to columns of the SNP data output file
            self.pheno_strains now contains a list of phenotype's strain names that are also found in the SNP data output file
    '''
  ...
end
```


```
#!python
def _load_snp_strain_names(self, infile):
    '''
        Function to load and the strain names of the snp datasets
        
        Arguments:
            infile: A file containing a header for each SNP genotype set (132K, 4M, 65M, 12M, etc...) and a list of strain spellings (column-wise)
        
        Returns:
            snp_strain_names now contains strain names for ALL snp sets
    '''
  ...
end
```

```
#!python 
def _lookup_official_names(self, unofficial_list):
    '''
        Function to lookup the official names given an unofficial_list
        
        Arguments:
            unofficial_list: A single name or list of names to lookup
        
        Returns:
            A single name or list of official names. Will be exact same size and correspond to unofficial_list, or an exception occurs
    '''
  ...
end
``` 

Finally, a function writes the processed phenotypes into a format expected by the required algorithm to disk:

```
#!python
def generate_phenotype_files(self, outdir=None):
    ''' This function saves the processed phenotype information into a file in the required formats for emma and emmax to outdir'''
  ...
end
```
  
---
## Running the EMMA algorithm ##
  
Once genotype and phenotype files have been processed, the EMMA association algorithm can be run. This is performed using the 'run' function:

```
#!python
def run(self, snp_set=None, emma_type=None, geno_indir=None, phenos_indir=None, outdir=None):
    ''' 
        Function to run either EMMA and EMMAX
        
        Arguments:
            snp_set:            132K, 4M, 65M, 12M, etc...
            emma_type:          'emma' to run emma or 'emmax' to run emmax
            geno_indir:         The location where generate_genotype_files() saved the processed genotype files
            phenos_indir:       The location where generate_phenotype_files() saved the processed phenotype files
            outdir:             Where you want the results to be saved 
            
        Returns:
            A file called 'emma_results' for emma or 'emmax_results.ps' for emmax
            Other run files will be included in the directory, but can be ignored or deleted
            
        NOTE:
            Due to computational requirments you cannot use 'emmax' and '65M' both as arguments
    '''
  ...
end
```
*NOTE: While BerndtEMMA supports SNP sets other than the 4 Million, the website currently does not. This functionality can easily be implemented on a machine with sufficient computational power, however.*
  
---
## Parsing the Results ##
Once the EMMA job has finished, PAFEX will convert the results into a common format and reduce dimensionality if necessary (ie. the 65M SNP set). The results are also optionally compressed. See the documentation on [BerndtEmma parsers](Doc_emma_parsers.md) for more information.
