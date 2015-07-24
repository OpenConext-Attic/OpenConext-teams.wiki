n the overview of the Group Providers page there is an ACL link which will show all Service Providers (SPs) currently in the ServiceRegistry with the 'rights' for these SP's. The list is dynamically build:

* If there is an entry for a SP Group ACL then it is displayed if (and only if) there is a corresponding SP entry in the ServiceRegistry
* For all SP's in the ServiceRegistry where no SP Group ACL exists a new one is created with default no 'rights' (conform the description in the BACKLOG-63)

There is no option to delete SP Group ACL, because this would not make sense (the record will be created on-the-fly after revisiting the page) as the default setting (no rights) is the same as the absence of an Group ACL for a certain SP. The ACL list is used in api.surfconext.nl to ensure no group and/ or member data is returned in OpenSocial / VOOT requests of SP's.

If a SP is granted 'Allow groups' no groups information (getGroups, getGroup) is returned from the Group Provider. If a SP is granted 'Allow members' no members information (getPeople) is returned from the Group Provider.
