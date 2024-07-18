Redis Message System
----
[Redis](http://http://redis.io/) is an open source, advanced key-value store. It is often referred to as a data structure server since keys can contain strings, hashes, lists, sets and sorted sets. Our lab uses redis to communicate small pieces of data between layers of code. It is installed simply by including ```gem redis``` in the [Gemfile](Doc_ror.md), running ```bundle install```, and restarting the machine.  
  
## UWF tags
Particular usage by the website includes indicating the status of a Unified Workflow run by adding specific text tags to the  ```job_ID:progress:log``` list (where ```job_ID``` is in the format ```user_last_name.user_first_name.user_directory_key:job_prefix.job_directory_key```. These tags are read by an AJAX polled **'progress'** action in the **'uwf'** controller. The AJAX polling is initiated in the **'uwf/show'** view which uses jQuery to change the color on each text to indicate run state when it is updated with the following:
### The [uwf sidekiq worker](Doc_sidekiq.md): 
+ #### ```'started'``` --  a UWF job has started
+ #### ```'configuring-gwa'``` --  the Berndt Emma configuration file is being generated
+ #### ```'run-gwa'``` -- The Berndt Emma wrapper script has started
+ #### ```'configuring-circos'``` -- The Berndt Emma wrapper has finished and the Circos configuration file is being generated
+ #### ```'starting-circos'``` --  The Circos generator script is running
### The [BerndtEMMA](Doc_berndt_emma.md) wrapper indicates the progress of the association algorithms and result file post-processing with tags:
+ #### ```'reading-phenotypes'``` --  the phenotype file has been read
+ #### ```'processing-phenotypes'``` --  the phenotype file has been successfully processed
+ #### ```'processing-genotypes'``` --  the genotypes has been successfully processed
+ #### ```'running-associations'``` --  the association algorithm has begun running
+ #### ```'post-processing'``` --  the association algorithm has finished running and post processing is occuring
### and the [Circos Configuratin](Doc_circos_config.md) script, which reports on the progress of the circos plot generation:
+ #### ```'populating-tracks'``` --  datatracks in the Circos plot are being populated
+ #### ```'generating-datapoints'``` --  datapoints are being generated from the association algorithm results
+ #### ```'drawing-image'``` --  the Circos image is being written to disk
_When the job is finished, the ```job_ID:finished``` value is set to ```true```_  
_All these variables but the finished flag are set to auto expire after 24 hours_
  
  
## Stat Worker tags  
Another usage is though passing the results of a [Stat Worker](Doc_sidekiq.md) sidekiq job. These values are read by the AJAX polled __'check_stats'__ action in the __'phenotype'__ controller. The AJAX polling is started by the __'phenotype/submit'__ view on load.  
##### Once these values are loaded a table on the page is populated with them:   
+ #### ```job_id:strains``` -- A list of strains used in the statistical analysis  
+ #### ```job_id:means``` -- A corresponding list of means  
+ #### ```job_id:stderrs``` -- A corresponding list of standard errors  
+ #### ```job_id:letters``` -- Letters indicating which Tukey HSD group a particular strain belongs to.  
_These variable are set to auto expire after 10 minutes_

Redis key:value stores can be accessed in a web browser using the nifty [Redis Commander](https://github.com/nearinfinity/redis-commander).