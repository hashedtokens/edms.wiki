EDMS helps you do `magic` with your endpoints. In this page we'll discuss all the possibilities through which EQP related tasks become significantly simplified. 

#### What is the expansion for `EQP` ?
* `E`: Endpoint
* `Q`: ReQuest, 
* `P`: ResPonse
 
It's abbreviated this way because, every endpoint is linked to multiple QP pairs

***
#### What is `Merging Ops` ?
Merging is the process of combining multiple datasets under a specific tag or a label of a particular row. It's a nearly similar and generic operation across `Collections`, `RepoView`, and `WebView`. 

***
#### What is `Tag Level Merging` ?
Every row in any list view can have arbitrary number of tags linked to it. Users can simply click on the rows of their interest and apply Tag Merging. It combines the underlying data


***
#### Can I deploy EDMS on the cloud as opposed to running locally ?
Yes, EDMS runs via containers. Should you have a cloud instance, just run the containers. Make sure to authorize the access through your machine

***
#### Can I create `Collections` from other datasets like `RepoView` or `WebView` ?
Yes, perfectly possible. Everything can be moved in or out of Collections except for `Takeouts`


***
#### What's the purpose of `Collections` ?
Collections is equivalent to EQP data in a Group or like that of a Folder. This is the central EQP data store from where one can perform other operations. 

***
#### What is `multiple EQP data` ?
This is one of the core purposes for creating EDMS. A good example can illustrate the point better. Say, a user hits a `/login` endpoint. It can give different responses and take different inputs depending on who is signing in. It implies, the Request, and Response for the very same endpoint per CRUD operation is different. 

Developers need to have this information in hand because they are writing logic where branching needs to be taken care of. 
```
if login.response = X: do f()
if login.response and login.request = Y: do g() & h()
```
To handle this kind of situation, we need to _explicitly store the EQP data_ for the same endpoint. EDMS ensures this is possible. 

***
#### Is there any limit to the amount of EQP data that EDMS can handle ?
No, you can save as much as your storage device permits. 

***

#### Is `RepoView Takeout` specific to a Git repository service provider ?
Nope, the data is created such that it's easy to be handled by any Git service. 

***

#### Can I migrate my endpoints from elsewhere into EDMS ?
Yes, simply use `EDMS API`. It automates your testing or data collection pipeline from anywhere into EDMS. 

***

#### How to create `EQP data` for Git repos ?
* Go to `Repo View`, 
* Choose the row (EQP Data) you'd like to put into your favorite Git repo
* Right mouse click on the row, and apply `Takeout`, give a name to the folder 
* Go to the path `<your/host/path>/<edms-data>` to see the folder 
* Copy the folder into your repository path

***

#### What is `EDMS API` and `RepoView Takeout` ?
This is one of the superpowers of EDMS. It helps you move data from EDMS into any repository you like. 

***

#### Can I move data from EDMS running on my laptop into my desktop EDMS ?
Yes, simply apply Export from your source, which is laptop in this case. Then, place the data into the destination EDMS instance. 

***
#### What's the difference between `EDMS databackup` and `Import/Export` ?
`Backup` refers to copying your entire storage directory of EDMS application from one machine to another.`Import/Export` helps you transfer specific data from one EDMS instance to another. 

***
#### Does EDMS have a dedicated `Backup` option ?
Since `backup` is nothing more than copying the directory connected to the running container to another EDMS instance, no additional procedure has been setup


***
#### What kind of EDMS data is stored in running containers ?
It can be some data that the application needs during run-time. Not something of any interest to the end-user. 

***
#### Is it possible to store `Mock EQP data` into EDMS ?
Yes, you have to use `EDMS API` via collections endpoint. Natively EDMS UI doesn't support this feature. 

***
#### How different is `TestView` from `EDMS API` ?
TestView is more for developers wanting to use UI for doing the API test. EDMS API is aimed for backend developers and for bulk automation. The latter is more advanced, has more customizations than the former. 
