# Storage Model

Data is primarily stored in `SQLite Db` and `on-disk`. The model we adopted is that of an aggregated, flattened storage which in turn are organized into collections. EQP data is stored in EID folders in two directories
* History : all data one gets to Test is maintained here 
* Saved : which the user wants to save are kept in the central storage

## Limits 
There's `no storage limit` to how much one would like to have in their EDMS application. It's limited to user's file system provided limits. 

## Collections 
A set of SQLite Dbs where the EID information is indexed, but not stored. The actual data is stored on disk in `globalEQPData`. This implies, we keep only one copy of EQP on the disk. One should however remember that duplicate EQP data is always a possibility. The following example illustrates the idea
```
E123: /some/random/endpoint, QP,header:5
E345: /some/random/endpoint, QP,headers:3
```

E123,and E345 have same endpoint string, but different QP or headers. This is necessary because in organizations one can have different servers doing the same thing for different purposes, hitting the endpoints through different subdomains. like `auth.company.com` and `data.security.com`. Hence, one can repurpose the endpoints for a variety of use cases
