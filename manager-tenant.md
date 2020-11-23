# Description  
This view will show tenant information as a list.
The view is composed from 3 areas: 
* The first one with a basic search area on which the user can filter tenants with a free-text search and based on the tenant status  
* A list of tenant in table form (show max x number of tenant and implement pagination)
* An area for the tenant details that will be visible only after the user has clicked on the specific table row


## What do I mean with free-text search?    
Basically, whatever will be typed into the input search field will feed the search based on all the string type attributes.  

---  
This mock-up show the view when no table row has been clicked. 
![Manager/Tenant with no tenant selected](https://github.com/pc-codingavision/palermo-fe-final-project/blob/develop/wiki/images/manager/tenant/manager-tenant-list-no-selection.png)  

---  
This mock-up show the view when a tenant has been selected on the table.
All the field are read-only and no information can be modified.
![Manager/Tenant with tenant selected](https://github.com/pc-codingavision/palermo-fe-final-project/blob/develop/wiki/images/manager/tenant/manager-tenant-list-with-selection.png)  

--- 
This mock-up shows the view as soon as the user try to edit the tenant. All the field become modifiable and buttons text and functionality change accordingly.
![Manager/Tenant Edit](https://github.com/pc-codingavision/palermo-fe-final-project/blob/develop/wiki/images/manager/tenant/manager-tenant-list-edit.png)  

---  
![Manager/Tenant Save](https://github.com/pc-codingavision/palermo-fe-final-project/blob/develop/wiki/images/manager/tenant/manager-tenant-on-save.png)  

--- 
![Manager  Tenant Cancel](https://github.com/pc-codingavision/palermo-fe-final-project/blob/develop/wiki/images/manager/tenant/manager-tenant-modified-on-cancel.png)  

---  
![Manager / Tenant Delete](https://github.com/pc-codingavision/palermo-fe-final-project/blob/develop/wiki/images/manager/tenant/manager-tenant-list-with-selection-on-delete.png)