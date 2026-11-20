In this Wiki, the functional aspects of the UI are explained. EDMS is meant for storing, sharing, versioning, and indexing the endpoints. The UI is very much in line with the overall objective.

It has the following entries in the Menu bar segmented by their functionality. _View_ refers to the UI under a specific menu bar entry. 

* **Test View** : API or Endpoint testing related things are done in this view 
* **Collections** : Endpoints are grouped into various collections, similar to folders. Additionally Tags can also be added per collection providing an additional dimension to the overall organization of EQP data. 
* **Repo View**  : Git friendly data is generated from collections are indexed here. One has to apply Takeout option to make them ready for a repository. 
* **Web View** : Hosting endpoint data plays an important role in sharing EQP data with the public or even between teams internal to an organization
* **Import/Export** : EDMS data can be taken out or imported from elsewhere to be added into another EDMS instance. 

## Takeout vs Import/Export
Simply put, the data formats are different. The data generated via `takeout` is ready to be used for Web hosting and Git Repository purposes. It's a one way operation. But, `import/export` data is for another EDMS instance. So, they can be converted into _Collections_ if need be. 

## Common functionality
Most of the data in EDMS is shown as a paginated Tables in each of the Views. The options to manage the rows and columns per Table are also very much similar. Most of the data for views are generated from Collections. EDMS is also flexible enough to do it from other List based Views into Collections as well. 

**Tags** - one of the core feature of the EDMS and is part of all the List Views. 

Ops like `Adding, Deleting, Merging` can be done at two levels via _Tags_
* _EQP Tags_ - data associated with several tags can be combined by filtering out the tags
* _List Level Tags_ - higher level lists containing EQP data within them 

## Merging Ops 
A very `powerful feature` offered by EDMS where the data from any listview (collections, repoview, webview) can be merged at any level of granularity. This is something much needed in a `team setting` where a bunch of folks are working on a variety of endpoint collections, but want to combine them in all possible creative ways. Let's take a variety of scenarios. 

Say, we have following team members 
* Intern (I)
* Team Lead (TL)
* Product Manager (PM)
* Senior Developer (SD)

**Team Setting**
PM is working on a couple of products (P1,P2) with say 500 endpoints, but has a bunch of endpoints into at least 10 different collections (Cm, m=1,2,3.,10) for whatever way they are organized. The TL is handling say 6 Collections (Cp). Now, if the TL needs to share C5, C1 with the SD to assign a fun project for (I) just to modify like 10 or so endpoints. 

Let's see how EDMS facilitates this process effortlessly
* `Distribute` the endpoints for modifying the underlying logic - SD simply clone the collections, label them as `intern:v0`. Now, the (I) completes the task and shares the collections. 
* `Version` the EQP data into different collections - SD picks them up and labels TL, adds tags like `approved:v1.1`,`rejected:v2.1`
* `Merge` the endpoints - PM takes them, and merges them as a label `approved-P1`, and tags like `v1.1`

Merging helps PM handle versioning effortlessly without having to modify the actual endpoints in the code. Because only QP data gets modified, it's just done with a couple of clicks. Thus, EDMS facilitates organizing, and iterating EQP data effortlessly. 

