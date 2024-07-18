Ruby on Rails Models
----
There are 6 main models in the Ruby on Rails app:  
1) Group  
2) User  
3) Datafile  
4) Job  
5) Micropost  
6) Task  
  
There are also a few through tables used to connect these models:  
  
1) Communication -- A polymorphic through table connecting Microposts to Users/Groups  
2) Membership -- Connects Users to Groups  
  
There is nothing magical about these models-- they are just standard ruby models that are fairly self explanatory! 
  
---
##A few notes:
  
1) The User model has a before_create filter that will create a user directory on disk, in the ../data directory. This directory path is defined in the [globals.rb initializer](Doc_ror.md).    
2) The User also has a ```used_quota?``` method that returns a percent of their disk usage quota (Limited to 5Gb). This is defined in the config/initializer/globals.rb file as well.  
3) There are two types of Memberships: confirmed and unconfirmed. Users will only see microposts and groups in their page if they've confirmed memberships to the associated groups, which they can do with the group-management form. 
4)  Users and Jobs have redis keys (same as directory name) which are used to identify them in the [redis message queue system.](Doc_redis.md)  
5)  Datafiles have an ```process_local_file``` method to handle local file uploads, and a ```process_uploaded_file``` method to upload files from a browser. 
6) Datafiles also have a ```remove_file``` method to remove deleted datafiles.  
7) Datafiles are automatically filtered for UWF usage and flag if they pass the filter, through the ```check_uwf_compatibility``` method.
8) Only creator and assignees can change the state of the a Task.
  
  
---
##ERD##
  
An ERD diagram demonstrates the connection of these models: