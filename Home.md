* Sorts cannot be performed by dn, because it is technically not an attribute
* Inserts can only project dns at the moment
* dn and objectClass are predefined fields for LDAP and do not need to be explicitly defined in the metadata
 * "dn" is assumed to be downcased
 * "objectClass" is assumed to be cased as such
