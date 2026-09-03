# Block diagram

# Application Logic 
The core ideas behind the logic are as follows
* **`Pass-Through Handler`** which delegates the computationally intensive workloads to a different _process_ without blocking the endpoint execution inside the webserver. The process is no longer linked to the webserver anymore, and the payload is handed over through IPC from the webserver's request. 

* **`RWR Algorithm`** ensures that frontend and backend ops are maximally asynchronous i.e. without blocking each other. RWR should be expanded to R1-W-R2, where R stands for REST API call, and W for Websocket. In this particular system, Webserver is always on acting like a communication pipeline for triggers and not for payload delivery. 