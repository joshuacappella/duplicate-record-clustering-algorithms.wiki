**Database entry:** Describes a person, couple, or organization. Each entry contains identifying properties such as gender, location, phone number and a partner ID common between tables. 

**Duplicate entries:** Entries describing the same entity (person, couple, organization). They may not contain the exact same data. For example, one entry may be missing data present in the other, or one entry may have a typo, or an entry may be out of date of another.

**Property:** Used to describe a specific attribute of a database entry in terms of the results of a clustering algorithm on a first name, last name, email, street address, or phone number field. 

**Property cluster:** Contains list of database entries which share the same property according to clustering algorithm. 

**Property cluster table:** Contains list of property clusters. 

**Duplicate cluster:** Contains aggregate database entries with multiple common properties which are likely duplicates. This is the information returned to Kardia for a more expensive duplicate comparison. 