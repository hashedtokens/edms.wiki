# Block diagram
![block-diagram](https://github.com/hashedtokens/edms/blob/tmp/images/architecture.png)

* **`Webserver`** acts like a middle man, talks to UI and delegates the payload via IPC to compute. It doesn't do any db ops
* **`Compute`** is where most of the heavy weight lifting is done. It connects back to the webserver to deliver notification based on the status of a task. It's spawns processes for performing db and on-disk ops
* **`Storage Schemas`**, flat EQP data and SQlite files for meta-data are kept in the corresponding folders

# Application Logic 
In most of the light weight apps, one tends to use a DB call inside the endpoint handler; which is fine so long as the logic involving db transaction and the processing logic is not compute heavy i.e. the UI making the call not have to wait for a long time. In applications where we aim for the following features as given below, we need to rethink before we even get started
* `scalability` - serving a lot of something concurrently / parallelly, like lots of users or transactions.  
* `compute intensive` - there's some inherent need for latency intensive compute operation, like multiple db calls and aggregation. 

EDMS is aimed to process lots of EQP data and to prevent the UI from waiting. Users not getting blocked from doing whatever they like even with multiple tabs open and updates happening asynchronously at the backend and frontend. So, the core ideas used in building EDMS are as follows:
* **`Pass-Through Handler`** which delegates the computationally intensive workloads to a different _process_ without blocking the endpoint execution inside the webserver. The process is no longer linked to the webserver anymore, and the payload is handed over through IPC with any modifications from the webserver's request. Hence, a lot of child processes are launched as more requests as a function of requests without blocking anything. 


* **`RWR Algorithm`** ensures that frontend and backend ops are maximally asynchronous i.e. without blocking each other. RWR should be expanded to R1-W-R2, where R stands for REST API call, and W for Websocket. In this particular system, Webserver is always ON acting like a communication pipeline for triggers and not for payload delivery. 

   * R1 - REST API call made by the UI, received by Webserver
   * W - Websocket serving as a trigger for mainly notification purposes, it's always ON
   * R2 - REST API call after W trigger codes

* **`SQlite DB`** is used for for indexing purposes and meta-data of the EIDs as it natively offers query interface. 

* **`Flattened Global EQP Data`** is how we store the data associated per endpoints. _Flattened_ here means, we keep a simple list of all endpoints in one place for all the Views. Meta-data from these lists are organized inside SQlite tables. This information is loaded in the UI and updated according to the operations issued by the user. 

* **`Maximum Asynchronicity: Frontend / Backend`** ensures that UI states can be different even if open in multiple tabs. User receives notifications to apply an in-page refresh manually, and kept aware of how many updates happened on a per View basis. Frontend and Backend do their ops completely asynchronously. 