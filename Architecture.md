# Block diagram
![block-diagram](https://github.com/hashedtokens/edms/blob/tmp/images/architecture.png)

# Application Logic 
The core ideas used in building EDMS are as follows:
* **`Pass-Through Handler`** which delegates the computationally intensive workloads to a different _process_ without blocking the endpoint execution inside the webserver. The process is no longer linked to the webserver anymore, and the payload is handed over through IPC with any modifications from the webserver's request. Hence, a lot of child processes are launched as more requests as a function of requests without blocking anything. 


* **`RWR Algorithm`** ensures that frontend and backend ops are maximally asynchronous i.e. without blocking each other. RWR should be expanded to R1-W-R2, where R stands for REST API call, and W for Websocket. In this particular system, Webserver is always on acting like a communication pipeline for triggers and not for payload delivery. 

   * R1 - REST API call made by the UI, received by Webserver
   * W - Websocket serving as a trigger for mainly notification purposes
   * R2 - REST API call after W trigger codes

* **`SQlite DB`** is used for for indexing purposes and meta-data of the EIDs as it natively offers query interface. 