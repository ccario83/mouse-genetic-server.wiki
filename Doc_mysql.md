MySQL databases
---

Our lab stores information about SNP sets (alleles, VEP annotations, gene names, etc...) and Mouse Phenotypes in a MySQL database, accessible by the Ruby on Rails website application and Circos plot generator subscripts. We also have local copies of several of the Ensembl mus_musculus tables.  

---

## The SNP Databases ##
  
```
NOTE: The newest version of the website queries the mus_musculus tables to find SNP consequences and allele information.  
This change depreciates usage of the following tables: 
1) allele_frequencies  
2) VEP_consequences  
3) consequences  
4) genes  
5) mutations  
These tables have been left in the SNP databases to support older version of the code, however.
```
  
  
Each of the SNP databases should have the following structure and design:

1) **ERD** [Click Here](SNP_production.png) to see the Entity Relationship Diagram describing relationships between the SNP tables.  
2) **Design** The table design is described [here](http://3.bp.blogspot.com/-9t33hiW9l_Q/UGENN2ttutI/AAAAAAAAAjM/atU1CmuARsI/s1600/Missing-Piece.jpg).  
3) **Structure** The table structure is described [here](http://3.bp.blogspot.com/-9t33hiW9l_Q/UGENN2ttutI/AAAAAAAAAjM/atU1CmuARsI/s1600/Missing-Piece.jpg|here).  
4) **Relationship** -- The tables are accessed directly by the [circos track generator](Doc_circos_tracks)  scripts, which are written in python.  
  
These include:

### **lib/Circos/circos_VEP_track.py** ###
```
#!python

....

# Load Libraries
import MySQLdb          # 
import MySQLdb.cursors  # MySQL interface, for CGD
import csv              # For writing tab and comma seperated files
import argparse

....

# Get command line arguments and parse them
parser = argparse.ArgumentParser(description='This script will generate an Ensembl VEP annotation track data file suitable for Circos given a MHP data track, using local and mus_musculus_* tables.')
parser.add_argument('-H', '--host',                 action='store',         default='localhost',                      dest='host',        help='mysql --host')
parser.add_argument('-P', '--port',                 action='store',         default=3306,                             dest='port',        help='mysql --port')
parser.add_argument('-u', '--user',                 action='store',         default='',                               dest='user',        help='mysql --user')
parser.add_argument('-p', '--password',             action='store',         default='',                               dest='password',    help='mysql --password')
parser.add_argument('-s', '--snp_db',               action='store',         default='4M_production',                  dest='snp_db',      help='The database reference for rs numbers')
parser.add_argument('-c', '--mus_core_db',          action='store',         default='mus_musculus_core_67_37',        dest='mus_core_db', help='The ensembl mus_musculus_core_*_* database containing gene information')
parser.add_argument('-v', '--mus_var_db',           action='store',         default='mus_musculus_variation_67_37',   dest='mus_var_db',  help='The ensembl mus_musculus_variation_*_* database containing rsnum and chr/pos information')
parser.add_argument('-i', '--infile',               action='store',         default=None,                             dest='snp_if',      help='The name and location of the circos MHP track file')
parser.add_argument('-o', '--outfile',              action='store',         default=None,                             dest='circos_of',   help='The name and location to write the gene circos track file')
args = parser.parse_args()

# Some classes and their equivalent numeric encoding 
coded_classes =  {  'Intergenic':1,
                    'miRNA':2,
                    'Intronic':3,
                    'Border':4,
                    'Exonic':5,
                    'csSNP':6,
                    'cnSNP':7,
                  }


# To classify the SNP in the mus_musculus_variation table
SO_classification = {   'splice_acceptor_variant':          'Border',
                        'splice_donor_variant':             'Border',
                        'stop_gained':                      'Exonic',
                        'stop_lost':                        'Exonic',
                        'complex_change_in_transcript':     'Border',
                        'frameshift_variant':               'Exonic',
                        'initiator_codon_change':           'cnSNP',
                        'inframe_codon_loss':               'cnSNP',
                        'inframe_codon_gain':               'cnSNP',
                        'non_synonymous_codon':             'cnSNP',
                        'splice_region_variant':            'Border',
                        'incomplete_terminal_codon_variant':'Exonic',
                        'stop_retained_variant':            'cnSNP',
                        'synonymous_codon':               'cnSNP',
                        'coding_sequence_variant':          'Exonic',
                        'mature_miRNA_variant':             'miRNA',
                        '5_prime_UTR_variant':              'Exonic',
                        '3_prime_UTR_variant':              'Exonic',
                        'intron_variant':                   'Intronic',
                        'NMD_transcript_variant':           'Intergenic',
                        'nc_transcript_variant':            'Intergenic',
                        '2KB_upstream_variant':             'Intergenic',
                        '5KB_upstream_variant':             'Intergenic',
                        '500B_downstream_variant':          'Intergenic',
                        '5KB_downstream_variant':           'Intergenic',
                        'regulatory_region_variant':        'Intergenic',
                        'TF_binding_site_variant':          'Intergenic',
                        'intergenic_variant':               'Intergenic',
}
                  
.... open files ....


# Open the database connection
#print '\nEstablishing MySQL database connection HOST: %s, USER: %s, PASS: ****, DB: %s, PORT: %s' % (args.host, args.user, args.database, args.port)
snp_db_conn  = MySQLdb.connect(host=args.host, user=args.user, passwd=args.password, db=args.snp_db, port=int(args.port))
core_db_conn = MySQLdb.connect(host=args.host, user=args.user, passwd=args.password, db=args.mus_core_db, port=int(args.port))
var_db_conn  = MySQLdb.connect(host=args.host, user=args.user, passwd=args.password, db=args.mus_var_db, port=int(args.port))
snp_cur      = snp_db_conn.cursor(cursorclass=MySQLdb.cursors.DictCursor)
core_cur     = core_db_conn.cursor(cursorclass=MySQLdb.cursors.DictCursor)
var_cur      = var_db_conn.cursor(cursorclass=MySQLdb.cursors.DictCursor)

...

for snp in SNPs:
  
    # Get the rs number for this snp from the associated SNP database
    snp_cur.execute('''
    SELECT rs_number
    FROM snp_positions
    WHERE chromosome= '%d'
    AND position = '%d'
    ''' % ( long(snp['Chr']), (long(snp['Pos'])) ) )
    rs_num = snp_cur.fetchone()
    
    #print rs_num
    # If no rs number was found, skip to the next SNP
    if rs_num['rs_number'] == None:
        continue
    
    # Now get updated positional information for the latest mus_musculus_variation_*_* database
    var_cur.execute('''
    SELECT consequence_type
    FROM variation_feature
    WHERE variation_name ='%s'
    LIMIT 1
    ''' % ( rs_num['rs_number'] ))
    try:
        consequences = var_cur.fetchone()['consequence_type'].split(',')
    except Exception, e:
        continue
    
    # Get the simplified SO term and convert to local classifications 
    simplified_consequences = map(lambda k: SO_classification[k], consequences)
    
    .... encode for Circos .... 

    # Write results

```

and 

### **lib/Circos/circos_gene_track.py** ###
```
#!python

# Load Libraries
import MySQLdb          # 
import MySQLdb.cursors  # MySQL interface, for CGD
import csv              # For writing tab and comma seperated files
import argparse

....


# Get command line arguments and parse them
parser = argparse.ArgumentParser(description='This script will generate a gene track data file suitable for Circos given a MHP data track, using local and mus_musculus_* tables.')
parser.add_argument('-H', '--host',                 action='store',         default='localhost',                      dest='host',        help='mysql --host')
parser.add_argument('-P', '--port',                 action='store',         default=3306,                             dest='port',        help='mysql --port')
parser.add_argument('-u', '--user',                 action='store',         default='',                               dest='user',        help='mysql --user')
parser.add_argument('-p', '--password',             action='store',         default='',                               dest='password',    help='mysql --password')
parser.add_argument('-s', '--snp_db',               action='store',         default='4M_production',                  dest='snp_db',      help='The database reference for rs numbers')
parser.add_argument('-c', '--mus_core_db',          action='store',         default='mus_musculus_core_67_37',        dest='mus_core_db', help='The ensembl mus_musculus_core_*_* database containing gene information')
parser.add_argument('-v', '--mus_var_db',           action='store',         default='mus_musculus_variation_67_37',   dest='mus_var_db',  help='The ensembl mus_musculus_variation_*_* database containing rsnum and chr/pos information')
parser.add_argument('-i', '--infile',               action='store',         default=None,                             dest='snp_if',      help='The name and location of the circos MHP track file')
parser.add_argument('-o', '--outfile',              action='store',         default=None,                             dest='circos_of',   help='The name and location to write the gene circos track file')
args = parser.parse_args()

.... open files ....

# Open the database connections and cursors
#print '\nEstablishing MySQL database connection HOST: %s, USER: %s, PASS: ****, DB: %s, PORT: %s' % (args.host, args.user, args.database, args.port)
snp_db_conn  = MySQLdb.connect(host=args.host, user=args.user, passwd=args.password, db=args.snp_db, port=int(args.port))
core_db_conn = MySQLdb.connect(host=args.host, user=args.user, passwd=args.password, db=args.mus_core_db, port=int(args.port))
var_db_conn  = MySQLdb.connect(host=args.host, user=args.user, passwd=args.password, db=args.mus_var_db, port=int(args.port))
snp_cur      = snp_db_conn.cursor(cursorclass=MySQLdb.cursors.DictCursor)
core_cur     = core_db_conn.cursor(cursorclass=MySQLdb.cursors.DictCursor)
var_cur      = var_db_conn.cursor(cursorclass=MySQLdb.cursors.DictCursor)


for snp in SNPs:
    #print "%d CHR: %s POS: %s" % (len(results), snp['Chr'], snp['Pos'])
    
    # Get the rs number for this snp from the SNP database
    snp_cur.execute('''
    SELECT rs_number
    FROM snp_positions
    WHERE chromosome= '%d'
    AND position = '%d'
    ''' % ( long(snp['Chr']), (long(snp['Pos'])) ) )
    rs_num = snp_cur.fetchone()
    
    #print rs_num
    # If no rs number was found, skip to the next SNP
    if rs_num['rs_number'] == None:
        continue
    
    # Now get updated positional information for the latest mus_musculus_variation database
    var_cur.execute('''
    SELECT chromo.name AS chromosome, var.seq_region_start AS position
    FROM variation_feature var
    INNER JOIN seq_region chromo ON var.seq_region_id = chromo.seq_region_id
    WHERE var.variation_name ='%s' 
    LIMIT 1
    ''' % ( rs_num['rs_number'] ))
    new_loc = var_cur.fetchone()
    #print new_loc
    # If no rs number was found, skip to the next SNP
    if new_loc == None:
        continue
    chromo = new_loc['chromosome']
    pos = new_loc['position']
    
    
    # Get the gene using the updated coordinates from the mus_musculus_core table
    #NOTE: This uses complicated joins on ensembl's mus_musculus tables. See their documentation at http://useast.ensembl.org/info/docs/api/core/core_schema.html
    #NOTE: external_db_id is set to 1400, which corresponds to MGISymbol. A separate join was not really required for this and would have wasted time
    core_cur.execute('''
        SELECT x.display_label, s.name, g.seq_region_start, g.seq_region_end, LEAST(ABS(cast(g.seq_region_start as signed) - %d), ABS(cast(g.seq_region_end as signed) - %d)) as distance
        FROM gene g 
        INNER JOIN seq_region s ON s.seq_region_id = g.seq_region_id 
        INNER JOIN xref x ON x.xref_id = g.display_xref_id 
        WHERE s.name= '%s' AND external_db_id = 1400
        ORDER BY LEAST(ABS(cast(g.seq_region_start as signed) - %d), ABS(cast(g.seq_region_end as signed) - %d))
        LIMIT 1 ''' % ( long(pos), long(pos), chromo, long(pos), long(pos) ) )
    snp_id = core_cur.fetchone()
    if snp_id:
        snp_id['name'] = (20 if(snp_id['name'] == 'X') else snp_id['name'])

.... store snp ....

.... Consolidate shared genes ....

# Write the results to an output file

....

```
---
  
  
  
## The Phenotype Database ##

1) **ERD** [Click Here](phenotypes.png) to see the Entity Relationship Diagram describing relationships between the phenotype tables.  
2) **Design** The table design is described [here](Doc_mysql_pheno_design.md)  
3) **Structure** The table structure is described [here](Doc_mysql_pheno_structure.md)  
4) **Relationship** -- These tables are accessed by a few phenotype controller actions that use Ruby ActiveRecord models.


The phenotype controller actions are shown first: 
### **app/controllers/phenotypes_controller.rb** ###
```
#!ruby

require 'securerandom'
require 'jobber'

class PhenotypesController < ApplicationController
  def index
  end
    
 ...
  
  # The landing page after the phnotypes are selected
  def show
    @mpath_id = params['MPATH'].to_i
    @anat_id =  params['MA'].to_i

    # Set the mpath to a better default value if neccessary
    if @mpath_id == 0
        @mapth_id = 458
    end

    # Select the Diagnoses with this mpath/manat combination, join the mice strain names, ages, and codes
    @mice = Diagnosis.where(:mouse_anatomy_term_id => @anat_id, :path_base_term_id => @mpath_id)
    @mice = @mice.joins(:mouse => :strain).select('strains.name AS strain, age, code')
    # Get all the strain names, the minimum/maximum ages and all codes
    @all_strains = Mouse.joins(:strain).select(:name).map(&:name).uniq!.sort!
    @very_youngest = @mice.minimum(:age)
    @very_oldest = @mice.maximum(:age)
    @all_codes = @mice.select(:code).map(&:code).uniq!

  end

  # This is an AJAX JSON action to update page data when the user changes selections
  def query
    # Get the requested filters
    @mpath_id           = params['mpath'].to_i
    @anat_id            = params['anat'].to_i
    @selelected_strains = params['selected_strains']
    @youngest           = params['youngest'].to_i
    @oldest             = params['oldest'].to_i
    @code               = params['code']
    @sex                = params['sex']


    # Filter mice first by age or code, if a code was selected
    @mice = Mouse.new
    if (@code == '')
        @mice = Mouse.joins(:strain).select(['mice.id', :name, :age, :sex]).where("age >= :youngest AND age <= :oldest", :youngest => @youngest, :oldest => @oldest)
    else
        @mice = Mouse.joins(:strain).select(['mice.id', :name, :age, :sex, :code]).where(:code => @code)
    end

    # Then filter by sex
    if not @sex == 'B'
        @mice = @mice.where(:sex => @sex)
    end
    
    # Eventually filter by strain??
    
    
    # Update the filters based on the actual results
    @strains = @mice.select(:name).map(&:name).sort
    @youngest = @mice.minimum(:age)
    @oldest = @mice.maximum(:age)
    if @mice.map(&:sex).uniq.length == 2
        @sex = 'B'
    end

    # Prepare severity and frequency arrays
    @severities = {}
    @frequencies = {}
    # For each sex
    @mice.map(&:sex).uniq.each do |sex|
        # Get the mice ids for this sex
        @sexed_mice = @mice.where(:sex => sex)
        @sexed_strains = @sexed_mice.select(:name).map(&:name).sort
        @ids = @sexed_mice.map(&:id)
        
        # Get the scores for these mice after filtering by mpath/anat ids, 
        @scores = Diagnosis.select([:mouse_id, :score]).where(:mouse_anatomy_term_id => @anat_id, :path_base_term_id => @mpath_id)
        @scores.where(:mouse_id => @ids)
        # Make a hash mapping mouse id to score
        @scores = Hash[@scores.map { |s| [s.mouse_id, s.score] }]
        
        # Make a list of strain names pointing to empty lists
        @results = Hash[@sexed_strains.uniq.zip(@sexed_strains.uniq.map { |v| [] })]

        # For each mouse falling in this age/sex selection, get the mpath/anat score or use 0
        @sexed_mice.each do |mouse|
            # Get this mouse's score
            @results[mouse.name].push(@scores[mouse.id].to_i)
        end
        
        # Generate severity and frequency values
        @severities[sex] = Hash[@results.map { |k,v| [k, v.sum/v.length.to_f] }]
        @frequencies[sex] = Hash[@results.map { |k,v| [k, (v.length-v.count(0))/v.length.to_f] }]
    end

    # Return the data to the client
    render :json => {:strains => @strains, :youngest => @youngest, :oldest => @oldest, :sex => @sex, :severities => @severities, :frequencies => @frequencies }.to_json
  end


  # This action is triggered when the user submits the phenotype selections
  def submit
    # Get the requested filters
    @mpath_id           = params['mpath'].to_i
    @anat_id            = params['anat'].to_i
    @selelected_strains = JSON.parse(params['selected_strains'])
    @youngest           = params['youngest'].to_i
    @oldest             = params['oldest'].to_i
    @code               = params['code']
    @sex                = params['sex']

    # Filter mice first by age
    @mice = Mouse.new
    if (@code == '')
        @mice = Mouse.joins(:strain).select(['mice.id', :name, :age, :sex]).where("age >= :youngest AND age <= :oldest", :youngest => @youngest, :oldest => @oldest)
    else
        @mice = Mouse.joins(:strain).select(['mice.id', :name, :age, :sex, :code]).where(:code => @code)
    end

    # Then by sex
    if not @sex == 'B'
        @mice = @mice.where(:sex => @sex)
    end
    
    # Eventually filter by strain??


    # Update the filters based on actual results
    @selected_strains = @mice.select(:name).map(&:name).uniq.sort
    #@youngest = @mice.minimum(:age)
    #@oldest = @mice.maximum(:age)
    #if @mice.map(&:sex).uniq.length == 2
    #    @sex = 'B'
    #end

    # Make a mapping of strain names to results (empty at the moment)
    @results = Hash[@selected_strains.zip(@selected_strains.map { |v| [] })]

    # Get the mice ids
    @ids = @mice.map(&:id)
    # Get the scores for these mice after filtering by mpath/anat ids, 
    @scores = Diagnosis.select([:mouse_id, :score]).where(:mouse_anatomy_term_id => @anat_id, :path_base_term_id => @mpath_id)
    @scores.where(:mouse_id => @ids)
    # Make a hash mapping mouse id to score
    @scores = Hash[@scores.map { |s| [s.mouse_id, s.score] }]
    # Populate the results
    @mice.each do |mouse|
        # Get this mouse's score
        @results[mouse.name].push(@scores[mouse.id].to_i)
    end
    
    
    # Prepare the data for and start the StatWorker
    @job_id = SecureRandom.hex(3)
    @strains = []
    @values = []
    @results.each do |strain, strain_values|
        strain_values.each do |value|
            @strains.push(strain)
            @values.push(value)
        end 
    end
    StatWorker.perform_async(@job_id, @values, @strains)
    
    
    # For the view, calculate the frequencies and ns for each strain add a lookup table for friendlier sex descriptions
    @ns = Hash[@results.map { |k,v| [k, v.length] }]
    @frequencies = Hash[@results.map { |k,v| [k, (v.length-v.count(0))/v.length.to_f] }]
    @sex_long = {'B'=>'Male & Female', 'M' => 'Male', 'F' => 'Female' }
  end


...


  # This action is triggered when the user accepts data on the stat page
  def analyze

... (The table lookups are very similar to the previous action)


    # Start a new UFW job using Jobber
...
  end
end

```
  
  
And the models defining the ActiveRecord Structure relationships are defined as follows:
### **app/models/mouse.rb**
```
#!ruby
class Mouse < ActiveRecord::Base

  establish_connection Rails.configuration.database_configuration["phenotype"]

  has_many :diagnoses
  has_many :special_tests
  belongs_to :strain

end
```
### **app/models/diagnosis.rb** ###
```
#!ruby
class Diagnosis < ActiveRecord::Base
  # attr_accessible :title, :body
  establish_connection Rails.configuration.database_configuration["phenotype"]
  
  belongs_to :mouse
  belongs_to :path_base_term
  belongs_to :mouse_anatomy_term
  belongs_to :disease_desc_term
  
end
```
### **app/models/special_test.rb** ###
```
#!ruby
class SpecialTest < ActiveRecord::Base
  establish_connection Rails.configuration.database_configuration["phenotype"]

  belongs_to :mouse
  belongs_to :test_name
  
end
```
### **app/models/strain.rb** ###
```
#!ruby
class Strain < ActiveRecord::Base
  # attr_accessible :title, :body
  establish_connection Rails.configuration.database_configuration["phenotype"]
  
  has_many :mice

end
```
### **app/models/test_name.rb** ###
```
#!ruby
class TestName < ActiveRecord::Base
  establish_connection Rails.configuration.database_configuration["phenotype"]

  has_many :special_tests
  
end
```
---

  
## Ensembl's Databases ##
Ensembl's mus_musculus tables are used to obtain SNP consequence and gene name annotations. The two primary tables required for this information are the __core__ and __variation__ databases. They can be installed/updated using the following steps:  
1) Download the desired MySQL dumps from [Ensembl](ftp://ftp.ensembl.org/pub/current_mysql/).  
2) Extract the databases into MySQL.   
3) Put an index on the ```variation_name``` and ```seq_region_start``` columns in the mus_musculus_variation  variation table.  
4) Modify lib/Circos/database.conf by changing the values of the __mus_core_db__ and __mus_var_db__ variables to the correct database versions  

---
## Ruby on Rails Databases ##
Please refer to the [Models](Doc_ror_models.md) page for information on these.