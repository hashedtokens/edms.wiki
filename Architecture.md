# Block diagram

# Application Logic 
The core idea puts to use a technique called as **`Pass-Through Handler`** which delegates the computationally intensive workloads to a different _process_ without blocking the endpoint execution inside the webserver. The process is no longer linked to the webserver anymore, and the payload is handed over through IPC from the webserver's request. 