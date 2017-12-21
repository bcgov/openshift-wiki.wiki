Open /etc/resolv.conf  
It has line of "search <project name>.svc.cluster.local svc.cluster.local cluster.local dmz gov.bc.ca hs.advsol.tech" . 

When one pod needs to communicate to another one, use the following format
<service name>.<project name>.svc.cluster.local. 