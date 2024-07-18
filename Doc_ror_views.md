Views
---

The views are fairly standard for a Ruby on Rails app and can be found in the app/views folder. Since most of the HTML of the site is user or group centric, the views are organized into three locations:
  
1) app/views/users/ -- All views and partials specific to the user page, including the left, center, and right panel partials, new datafile and job forms, group management forms, and any AJAX javascript partials for a user.  
2) app/views/groups/ -- All views and partials specific to the group page, including left, center, and right panel partials, member management forms, and AJAX javascript partials for a group.  
3) app/views/shared/ -- Any views that can either be rendered in a group or user context. This include job and datafile display partials. Many of these partials use a variable called ```@viewer``` which can either be a user or group object depending on the context (ie. who is viewing this shared partial). 

The CRUD operations are handled with AJAX/javascript views in the respective model folders. 

---
## Convention
  
It is worth noting that many of the lowest nested partials contain variable definitions at the top which attempt to find sensible defaults using ruby's ```||=``` operator. This allows a partial to render variable information without the need to pass the variable state through each level of partial nestings. A class variable prefixed with ```@``` would have been available to each of these partials anyway, but local variables (not prefixed with ```@```) are more often used in the partial so that the programmer is explicitly aware of the data being passed and displayed. This is fairly atypical of most ruby on rails apps, but is used to reduce programming errors where a class variable defined in a controller is accidentally mis-used in the complicated chain of nested of views/partials. 
  
---
## AJAX views
  
Much of the functionality on the group and user pages occurs through AJAX calls. Many of these calls result in the rendering of a javascript .erb partial instead of HTML. Once ruby renders the javascript view, the code is sent to the browser to be executed through a javascript engine rather than rendered through the HTML engine. These AJAX calls are used particularity with CRUD operations and to reload panel divs (ie. the reload methods for datafiles, groups, users, jobs, tasks, and microposts). 


---
##Simple Form For Overrides
  
Another quirk of this website is that a lot of the AJAX forms are rendered with simple_form_for but not submitted with it. The ```:remote => true``` parameter for simple_form_for was not working as intended with the bootstrap themed modal windows, so the submit buttons are attached to an AJAX submit with the ```attach_submit``` function found in the app/assets/javascripts/ajax_and_pizzaz.js file instead. The biggest drawback to this approach is that these submits must be reattached each time a AJAX update occurs, which is why you will see this call in a lot of the javascript views rendered on CRUD and reload operations. 

---
## Prezi
Please see more detailed information in the [Social Site Prezi](prezis.md).
