# What is RBAC?
### RBAC is nothing more than the idea of assigning system access to users based on their role within an organization. 
### RBAC has the following types of users:
* Account owner - The account owner is the primary contact for the account and has full permissions to execute all capabilities for every product available. Each account has a single account owner.
* Account user - The account user is a user who has been added by the account owner and has been assigned to specific product or account roles.
### The account owner is the only user who can perform the following actions:
* Create new users, modify existing users, and delete users.
* Make changes to contacts, including the billing contact.
### Multiple-product roles
* Multiple-product roles grant access to resources that are associated with multiple products.
* RBAC has the following multiple-product roles:
1. Full Access - The Full Access role has permissions to create, read, update, and delete resources within multiple designated products.
2. Read-only Access - The Read-only Access role has permissions to view resources within multiple designated products.
### Custom roles
* Custom roles enable account owners to assign users different permissions for different products. After a user is assigned * custom roles, those roles can only be changed on a per-product basis.
* RBAC has the following custom roles:
1. Product:admin - The Product Admin role has permissions to create, read, update, and delete resources for the designated product.
2. Product:creator - The Product Creator role has permissions to create, read, and update resources for the designated product. This role cannot delete a resource. All destructive actions are prohibited.
3. Product:observer - The Product Observer role has permissions to read given resources for the designated product. This role is read-only.
###  Account roles
* Assign the following account roles to the users who manage your Rackspace customer account:
1. Billing:admin - The Billing Admin role has permissions to create, read, update, and delete billing and payment resources for the designated product.
2. Billing:observer - The Billing Observer role has permissions to read billing and payment resources for the designated product. This role is read-only.

