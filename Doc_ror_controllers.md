Controllers
---
While the controller code for the site is nothing special for a RoR developer, there are a few items to note. 

For one, most of the site logic is handled in either the User or Group controller, found in the app/controller/ directory. The approach is straight-forward-- the show actions will pull all page and panel information into class variables, and then the view/partial chain is rendered (usually the class variables are loaded explicitly into local view variables in the last nested partials as mentioned in the [views page](Doc_ror_views.md), however). The controllers try to verify user access for most operations before they are performed.
  
The CRUD operations are left to their respective model's controllers (eg. the delete datafile operation is handled by the Datafile Controller's destroy Action). Most of these are AJAX functions.  

The User controller has several additional actions that respond to group management, including operations like 'Accept' 'Join', 'Leave', or 'Delete' group.

The Phenotype controller is responsible for many database lookups, which are described in the [Phenotype Explorer Prezi](prezis.md).

---
## Prezi
Please see more detailed information in the [Social Site Prezi](prezis.md).