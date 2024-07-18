Website Documentation
---
This website is a conglomeration of many pieces of code collected over several years and integrated into what we referred to as our software stack. A diagram of the stack organization is shown below.  

### The Software Stack Layers
One way of conceptualizing and understanding our site is to think about the workflow and the tools it provides. Another is to think about how the code is organized and interconnected. This latter is more for convient for developers wishing to understand and extend functionally of our site. From this perspective, the stack components can be divided into 3 broad layers:
  
1. The presentation layers (0-2) -- Scripts concerned with generating HTML and corresponding CSS/javascript styling/design.  
2. The middleware layers (2-8) -- Ruby on Rails code that handles information of individual jobs within the workflow and provide the social framework to share communication, data, and results. This layer also includes databases and message queue systems.   
3. The processing layers (9-E) -- Programs that perform individualized tasks to process raw data. These programs are the real nuts and bolts of the system and do the heavy lifting.   

From a design perspective, these layers also roughly correspond to the resource efficiency of the languages they were developed in. The processing layer is written mostly in client-side user-friendly but computationally inefficient scripting languages (HTML, CSS, jQuery/javascript). Middleware layer components are written in ruby, python, or perl, which are somewhere between light-weight and efficient. Finally, the processing layer employs the powerful brutish languages (C, C++, awk, etc..), which are harder to code but much faster.

### The Sofware Stack Functions 
The software stack is more finely divided by function as indicated by color:  
  
1. Purple -- Serve content  
2. Red -- Manage content  
3. Blue -- Retrieve content and data  
4. Teal -- Interface with data generating scripts  
5. Green -- Generate, analyze data  
6. Black -- Manipulate data, parse results  

### The Stack Orginization
![Mouse](software_stack.png)

### Stack Documentation
_Click on a stack below for more information about it_:

* 0 -- [Services available to the public](Doc_web.md "The Web")
* 1 -- [Apache/Nginix Web Servers](Doc_servers.md "")
* 2 -- [Ruby on Rails Application Configuration](Doc_ror.md "")
* 3 -- [Sidekiq Job Manager](Doc_sidekiq.md "")
* 4 -- [Redis Message System](Doc_redis.md "")
* 5 -- [MySQL databases](Doc_mysql.md "")
* 6 -- [Ruby on Rails Models](Doc_ror_models.md "")
* 7 -- [Ruby on Rails Views](Doc_ror_views.md "")
* 8 -- [Ruby on Rails Controllers](Doc_ror_controllers.md "")
* 9 -- [Circos Configuration Script](Doc_circos_config.md "")
* A -- [Berndt Emma Job Wrapper](Doc_berndt_emma.md "")
* B -- [Circos](Doc_circos.md "")
* C -- [EMMA Algorithms](Doc_emmas.md "")
* D -- [Circos Track Generators](Doc_circos_tracks.md "")
* E -- [EMMA Result Parsers](Doc_emma_parsers.md "")