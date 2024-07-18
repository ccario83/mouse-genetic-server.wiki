#Circos Configuration Script

This script, lib/Circos/circos_generator.py, is used to perform the following tasks related to the interactive Circos plots:
  
1) Reads its configuration file to determine which tracks should be included in the image.  
2) Directs corresponding sub-scripts to generate Circos compatible datafiles for these tracks.  
3) Generates Circos configuration code for these tracks and writes a Circos configuration file (see the [Circos](www.circos.ca) documentation for details on these files).  
4) Calls Circos with this configuration file and waits for it to finish.  
5) Adds some special SVG to the resulting image to make it interactive.  
6) Generates a result file which combines the data from the tracks for the user to download.  
  
---
## Starting the Circos Generator ##
  
The circos_generator.py script is called by the UWF or circos [Workers](Doc_sidekiq.md) using just a couple lines of code:  
```
#!ruby
        # Run the Circos Generator Script
        cmd = "python #{CIRCOS_PATH}circos_generator.py -p #{location}"
        system(cmd)
```
  
  
__CIRCOS_PATH__ is defined in the Ruby on Rails [config/initializers/paths.rb](Doc_ror.md) file, which points to lib/Circos. __location__ is the directory to place the plot data files. At this point the circos_generator.py configuration file has been generated and is located in this directory. The Circos generator knows to look for it there, and to find the database config file in the __lib/Circos__ directory.
  

---
## The Circos configuration file ##
This is a simple file to direct circos_generator.py on which tracks to plot, and their relative size. This is a ruby on rails .erb file, which means that rails will render this template by filling in appropriate values.

### **app/views/uwf/CG_conf_template.erb** ###
```
#!dosini
## All general settings should be specified here
[general]
## redis_key is used to report to redis stati, use -1 to disable this
redis_key = <%= redis_key %>
## Circos values for space between tracks and where they start being plotted.
track_spacing = 3
start_radius  = 15
## This is required
emma_file = <%= emma_result_file %>
## These 3 are optional (defaults to -1) 
chromosome = <%= chromosome %>
start_position = <%= start_position %>
stop_position = <%= stop_position %>
## This is how many bp should be consolidated into a single point for visualization purposes. 
## The best scoring SNP in each bin will represent it.
## Be careful with this parameter, do at least 10000 for the full genome. (10000000 recommended)
bin_size = <%= bin_size %>
## Make sure you change the database in the database.conf file to reflect if other SNP sets are added
## database.conf is not yet a template file and is hard coded for 4M, in other words
snp_set = <%= snp_set %>

## Write the name of the track you'd like here surrounded by '[]'. 
## Choices are SNP_track, MHP_track, VEP_track, and PPH2_track at the moment
## They will be plotted inner to outer in the order they appear below starting at 'start radius'
## and separated by 'track_spacing'. Track widths can be 'small', 'medium', or 'large'
##   small = 1X (X depends on how many tracks)
##   medium = 4X
##   large = 8X
[SNP_track]
size    = small

[MHP_track]
size    = medium

[VEP_track]
size    = small

[gene_track]
size    = medium

## NOT YET IMPLEMENTED
##[PPH2_track]
##size    = medium

```

circos_generator.py will also load database configuration settings from the database.conf file:

### **lib/Circos/database.conf** ###
```
#!dosini
[database]
host        = www.berndtlab.pitt.edu
port        = 3306
user        = ror
password    = m1ckeym0use
## This will change if other SNP sets are supported. 
## What one can do here is make this file an erb template and have rails fill in this value before passing it to the circos_generator.py script
## EG. snp_db    = <%= snp_set %>_production
snp_db      = 4M_production
VEP_table   = vep_consequences
cons_table  = consequences
mut_table   = mutations
mus_core_db = mus_musculus_core_67_37
mus_var_db  = mus_musculus_variation_67_37
```

---
## Circos Sub Tracks ##
 
See [documentation](Doc_circos_tracks.md) 

---
## Calling Circos ##
  
Circos is called with just two lines of code by circos_generator.py:
```
#!ruby

cmd = 'circos-0.62-1/bin/circos --conf %s --outputdir %s'%(circos_of, circos_od)
print cmd
```
  
The __--conf__ flag is the location of the newly generated circos config file, and the __--outputdir__ is the current plot directory given by the UWF or circos Worker.
  
---
## circos_image_mapper ##
  
The lib/Circos/circos_image_mapper.py script is designed to divide a Circos plot in to 20 equal segments so that each can be clicked on to generate a zoomed-in image of that region. This is accomplished by adding SVG code directly into a newly generated Circos SVG image. The script inserts SVG code for these wedge shaped transparent image maps and connect them to an __onClick__ function which will send the corresponding region's ```image_tag``` to a javascript function defined in app/assets/javascripts/interactive_circos_plot.js. The ```image_tag``` consists of a chromosome, start position, and stop position values separated by an underscore, which defines the region below the corresponding segment. Details can be found in the Circos [prezi](prezis.md). 
  
In the case of the full genome Circos plot, the image mapper knows to make the segments unequal in size, and uses sizes corresponding to the number of base pairs on each chromosome instead. 
  
---
## Result file generation ##
  
The downloadable results file associated with each Circos image is simply a merge of the plotted data from each of the tracks. A couple simple system calls to parse the track data into a single file is used (note, this is UNIX specific):

```
#!ruby
cmd = 'echo -e "Chr\tBin Start BP\tBin Stop BP\tSNPs per bin\tBest SNP BP\tBest SNP score\tBest SNP VEP annotation\tClosest Gene to Best SNP\tGene Center BP" > circos_data.txt'
subprocess.call(cmd, cwd = circos_od, shell=True, executable='/bin/bash')
cmd = "paste -d'\t' <(cut -f1,2,3,4 SNP_track.txt) <(cut -f3,4 MHP_track.txt) <(cut -f4 VEP_track.txt2) <(cut -f3,4 gene_track.txt) >> circos_data.txt"
subprocess.call(cmd, cwd = circos_od, shell=True, executable='/bin/bash')
```