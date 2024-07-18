Sidekiq Job Manager
----
## Description
Several types of worker jobs are defined to run in the background using the [sidekiq](https://github.com/mperham/sidekiq) job management system. Sidekiq abstracts the management of job processes that take a while (several seconds to minutes) to run so that the ruby on rails application can continue without thread blocking (ie. waiting for the process to finish). Sidekiq takes care of resource utilization and uses [redis](Doc_redis.md) to keep track of job states. Sidekiq is installed simply by adding ```gem sidekiq``` to the [Gemfile](Doc_ror.md), running ```bundle install```, and then starting the service with ```bundle exec sidekiq -q UWF -q default -c 50``` (The -c 50 is used only in production and indicates that 50 **c**oncurrent workers can run). The UWF queue handles association algorithm and circos jobs and the default queue handles all others (including the stat worker).

## The Workers
They workers used by this website are:  
  
1)  The UWF worker (Unified Workflow) which runs an EMMA association algorithm and creates the first full genome plot.  
2)  The Circos Worker which makes a single circos plot for a region of interest.  
3)  An EMMA Worker that will run an EMMA association algorithm (not currently utilized).  
4)  A Stat Worker that performs mean, standard error, and Tukey HSD significant groupings from strain phenotype severity data.  
  
Below is the code for these workers, which are fairly well internally documented.
  
### **app/workers/uwf_worker.rb** ###
```
#!ruby
require 'erb'

class UwfWorker

    include Sidekiq::Worker
    sidekiq_options queue: 'UWF'
    sidekiq_options retry: false
    
    def perform(job_id, chromosome = -1, start_position = -1, stop_position = -1, bin_size = 5000000)
        
        
        # Get the required parameters from the job ActiveRecord
        job = Job.find(job_id)
        job.state = 'Starting'
        job.save!
        emma_type = job.get_parameter('emma_type') 
        snp_set = job.get_parameter('snp_set')
        pheno_file = job.datafile.get_path
        job_location = job.directory
        job_key = job.redis_key
        owner_key = job.creator.redis_key
        redis_key = "#{owner_key}:#{job_key}"
        
        ## ----------- Push some redis keys -----------
        $redis.sadd   "#{redis_key}:progress:log","starting"
        $redis.expire "#{redis_key}:progress:log", 86400
        $redis.set    "#{redis_key}:completed", false
        $redis.expire "#{redis_key}:completed", 86400
        
        # Set the additional parameters in the job's ActiveRecord
        job.state = 'Progressing'
        job.save!
        
        
        ## ----------- Run EMMA -----------
        # Signal to redis that the configuration of emma has begun for this job
        $redis.sadd "#{redis_key}:progress:log",'configuring-gwa'
        
        # Declare other variables in the config file
        # snp_set        = defined above
        # pheno_file     = defined above
        # emma_type      = defined above
        # redis_key      = defined above
        
        location    = File.join(job_location, 'Plots')
        config_template = File.join(Rails.root,'app/views/uwf/CG_conf_template.erb')
        config_file     = File.join(location, 'CG.conf')
        
        
        # Determine paths for the BerndtEmma configuration file template ('BE.conf') and its destination
        config_template = File.join(Rails.root,'app/views/uwf/BE_conf_template.erb')
        config_file     = File.join(job_location, 'BE.conf')
        
        # Create the BerndtEmma config file with run parameters passed to this function
        config = ERB.new(File.read(config_template))
        File.open(config_file, 'w') { |f| f.write(config.result(binding)) }

        # Signal to redis that an EMMA algorighm analysis has begun for this job and run it
        $redis.sadd "#{redis_key}:progress:log",'starting-gwa'
        cmd = "python #{EMMA_PATH}BerndtEmma.py -c #{config_file} -p #{job_location}"
        puts cmd
        system(cmd)
        # Comment out the line above and uncomment the line below to simulate an EMMA job run by just copying the results from another location
        #FileUtils.cp('/raid/WWW/data/e38ff5/emmax_results.txt',job_location)
        ## ---------------------------------
        
        
        if $redis.exists "#{redis_key}:error:log"
            job.state = 'Failed'
            job.save!
            return
        end
        
        # Get the name of the result file for the circos plots, add it as a resultfile to the job. 
        result_filename  = emma_type + '_results.txt'
        result_directory = job_location
        job.resultfile   = File.join(result_directory, result_filename)
        # Create this as a datafile for the user
        datafile = job.creator.datafiles.new({:filename => result_filename, :directory => result_directory, :description => "Result for #{job.redis_key}" })
        datafile.save!
        
        
        ## ----------- Run Circos to make the full plot -----------
        # Signal to redis that circos plot configuration has begun for this job
        $redis.sadd "#{redis_key}:progress:log",'configuring-circos'
        
        # Declare other variables in the config file
        # redis_key      = defined above
        emma_result_file = job.resultfile
        # start_position = defined above
        # stop_position  = defined above
        # bin_size       = defined above
        # snp_set        = defined above
        
        # Get the path where plots should be saved, and create it
        location    = File.join(job_location, 'Plots')
        # Make a directory for this job to write output to
        Dir.mkdir(location)
        
        # Determine paths for the circos_generator configuration file template ('GC.conf') and its destination
        config_template = File.join(Rails.root,'app/views/uwf/CG_conf_template.erb')
        config_file     = File.join(location, 'CG.conf')
        
        # Create the Circos config file with run parameters passed to this function
        config = ERB.new(File.read(config_template))
        File.open(config_file, 'w') { |f| f.write(config.result(binding)) }


        # Signal to redis that the full genome Circos plot generation has begun, and run it
        $redis.sadd "#{redis_key}:progress:log",'starting-circos'
        cmd = "python #{CIRCOS_PATH}circos_generator.py -p #{location}"
        puts cmd
        system(cmd)
        
        if $redis.exists "#{redis_key}:error:log"
            job.state = 'Failed'
            job.save!
            return
        end
        
        
        # Signal to redis we are now all done!
        $redis.sadd "#{redis_key}:progress:log",'completed'
        $redis.set "#{redis_key}:completed", true
        $redis.sadd "#{redis_key}:ready_images",'-1_-1_-1'
        job.state = 'Completed'
        job.store_parameter({circos_root_url: File.join('/data', job.creator.redis_key, 'jobs', job.redis_key, 'Plots')})
        job.save!
        
    end
end
```
  
  
  
### **app/workers/circos_worker.rb** ###
```
#!ruby
require 'erb'

class CircosWorker
    
    include Sidekiq::Worker
    sidekiq_options queue: 'UWF'
    sidekiq_options retry: false
    
    def perform(job_ID, location, chromosome = -1, start_position = -1, stop_position = -1, bin_size = 5000000)
        job = Job.find(job_ID)
        # job_ID is needed for a circos_generator subprocesses to communicate its progress to redis
        # -1 indicates the subprocess should to write progress to STDOUT instead
        # A job_ID is really only specified for the first circos plot (the full chomosome plot) because we want to indicate to the user some progress indication while they wait
        job_ID = -1
        job_key = job.redis_key
        owner_key = job.creator.redis_key
        
        # Declare other variables in the config file
        #redis_key = "#{owner_key}:#{job_key}" # NOT NEEDED FOR SUB IMAGES
        emma_result_file = job.resultfile
        # start_position = defined during method call
        # stop_position  = defined during method call
        # bin_size       = defined during method call
        snp_set          = job.get_parameter('snp_set')
        
        # Make a directory for this job to write output to
        Dir.mkdir(location) unless File.exists?(location)
        
        # Determine paths for the circos_generator configuration file template ('GC.conf') and its destination
        config_template = File.join(Rails.root,'app/views/uwf/CG_conf_template.erb')
        config_file     = File.join(location, 'CG.conf')
        
        # Create the Circos config file with run parameters passed to this function
        config = ERB.new(File.read(config_template))
        File.open(config_file, 'w') { |f| f.write(config.result(binding)) }

        # Run the Circos Generator Script
        #puts "Circos running with job [#{job.id} #{location}, #{job.resultfile}, #{chromosome}, #{start_position}, #{stop_position}, #{bin_size}]"
        cmd = "python #{CIRCOS_PATH}circos_generator.py -p #{location}"
        puts cmd
        system(cmd)
        
        redis_key = "#{owner_key}:#{job_key}"
        $redis.sadd "#{redis_key}:ready_images:","#{chromosome}_#{start_position}_#{stop_position}"
        # All done!
    end
end
```
  
  
  
### **app/workers/emma_worker.rb** ###
```
#!ruby
require 'erb'

class EmmaWorker
    
    include Sidekiq::Worker
    sidekiq_options queue: 'EMMA'
    sidekiq_options retry: false
    
    def perform(job_ID, pheno_file, emma_type, snp_set)
        # Set the job location
        job_location    = File.join(USER_DATA_PATH, job_ID)
        # Get the BerndtEmma configuration template
        config_template = File.join(Rails.root,'app/views/uwf/BE_conf_template.erb')
        config_file     = File.join(job_location, "BE.conf")
        # And populate it with the parameters passed to this function
        message = ERB.new(File.read(config_template))
        File.open(config_file, "w") { |f| f.write(message.result(binding)) }

        # Run the EMMA Job
        puts "EMMA running with job [#{job_ID}]"
        cmd = "python #{EMMA_PATH}BerndtEmma.py -c #{config_file} -p #{job_location}"
        system(cmd)

        # All done!
    end
end

```
  

### **app/workers/stat_worker.rb** ###
```
#!ruby
require 'rinruby'

class StatWorker
    include Sidekiq::Worker
    sidekiq_options retry: false
    
    # Define a class variable to store rinruby R connections
    @@myr = {}
    # The function takes an owner key job key, list of individual values, and corresponding list of strains as arguments
    def perform(owner_key, job_key, values, strains)

    # To debug:
    # @@myr   = {}
    # job_key = '32da5c'
    # values  = [ 6,  8,  3,  3,  1,  1,  9,  9,  3,  0,  7,  6 ]
    # strains = ['a','a','b','b','b','b','a','a','a','b','a','b']
    # Now copy and paste from below

        # Create a new rinruby connection for this job
        @@myr[job_key] = RinRuby.new(echo = true, interactive = false)
        # Load the agricolae package
        @@myr[job_key].eval "library(agricolae)"
        # Import the values and strains into the R namespace
        @@myr[job_key].assign "values", values
        @@myr[job_key].assign "strains", strains
        # Convert the data to the dataframe and perform a analysis of variance on it, using strain as a factor 
        @@myr[job_key].eval "data = data.frame(values = values, strains = factor(strains))"
        @@myr[job_key].eval "amod <- aov(data$values ~ data$strains ,data)"
        # Perform a Tukey HSD test on the model to find strain significance groupings
        @@myr[job_key].eval "results <- HSD.test(amod, 'data$strains')"
        # Pull out the relavant data from the results
    # ===> NOTE: The agricolae package seems to switch between whether or not the '$groups' container is needed or not <=== 
        @@myr[job_key].eval "strains <- as.vector(results$groups$trt)"
        @@myr[job_key].eval "means <- as.vector(results$groups$means)"
        @@myr[job_key].eval "stderrs <- as.vector(results$means$std.err)"
        @@myr[job_key].eval "letters <- as.vector(results$groups$M)"

        # Bring these results back into ruby
        @returned_strains = @@myr[job_key].pull "strains"
        @returned_strains.map! { |x| x.rstrip() }
        @unsorted_means = @@myr[job_key].pull "means"
        @unsorted_stderrs = @@myr[job_key].pull "stderrs"
        @unsorted_letters = @@myr[job_key].pull "letters"

        # Sort the strains and prepare variables with sorted values
        @strains = @returned_strains.sort
        @means = []
        @stderrs = []
        @letters = []
        
        # Sort all the corresponding values by strain
        @strains.each do |strain|
            idx = @returned_strains.index strain
            @means.push @unsorted_means[idx]
            @stderrs.push @unsorted_stderrs[idx].nan?? 0.0 : @unsorted_stderrs[idx]
            @letters.push @unsorted_letters[idx]
        end
        
        # Push the results to redis for this job job_key. This will allow the RoR AJAX handling action to access them.
        $redis.sadd("#{owner_key}:#{job_key}:strains",@strains.to_json)
        $redis.sadd("#{owner_key}:#{job_key}:means",@means.to_json)
        $redis.sadd("#{owner_key}:#{job_key}:stderrs",@stderrs.to_json)
        $redis.sadd("#{owner_key}:#{job_key}:letters",@letters.to_json)

        # Set this data to expire in around 10 minutes
        $redis.expire("#{owner_key}:#{job_key}:strains", 600)
        $redis.expire("#{owner_key}:#{job_key}:means", 600)
        $redis.expire("#{owner_key}:#{job_key}:stderrs", 600)
        $redis.expire("#{owner_key}:#{job_key}:letters", 600)
        $redis.expire("#{owner_key}:#{job_key}", 650)
        
        # Quit this R session and remove it from active R jobs
        @@myr[job_key].quit
        @@myr.delete(job_key)
    end
end

```