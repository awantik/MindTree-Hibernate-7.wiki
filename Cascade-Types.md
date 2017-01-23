##Introduction
If there are tables related to each other, entity update/creation may not happen in all related tables. CascadeType provides the configuration, based on which the incomplete changes will be reverted back.

The options for rollback entity are as follows -
* CascadeType.Persist
* CascadeType.Merge
* CascadeType.Refresh
* CascadeType.Remove
* CascadeType.Detach
* CascadeType.All - If entity is not updated completely in all related tables, the rollback happens for all the above situations. 