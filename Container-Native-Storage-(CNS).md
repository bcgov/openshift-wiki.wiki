# Container Native Storage 
Documentation: 
https://access.redhat.com/documentation/en-us/red_hat_gluster_storage/3.3/html/container-native_storage_for_openshift_container_platform/

## Container Native Storage (CNS) vs Container Ready Storage (CRS)
* Container-Ready Storage is deployed as a stand-alone Red Hat Gluster Storage cluster that provides persistent storage to containers, unlike Container-Native Storage (CNS), which is deployed on top of an OpenShift Cluster.
* CNS DOES Dynamic provisioning. Dynamic provisioning enables provisioning of Red Hat Gluster Storage volume to a running application container without having to pre-create the volume. The volume will be created dynamically as the claim request comes in, and a volume of exactly the same size will be provisioned to the application containers
* CNS supports two storage types
  * BLOCK  (gluster-block): 
  * FILE (gluster-file)
* CRS supports FILE storage only

## CNS BLOCK vs CNS FILE
* Block storage allows the creation of high performance individual storage units. Unlike the traditional file storage capability that glusterfs supports, each storage volume/block device can be treated as an independent disk drive, so that each storage volume/block device can support an individual file system. 
* Block storage supports RWO only 
* FILE supports all access types (RWX, RWO, ...)

### FAQ
When to use BLOCK storage?
* Access is RWO
* for meetrics, logging, jenkins data
* non-critical, non-production data
* Deployment strategy "RECREATE"
* Single POD

When to use FILE storage?
* Access RWX is required
* Any deployment strategy
* POD scales to >1 
* If the data stored on PV is production data

How to convert an existing CSR PVC to CNS PVC manually? 
* Create a CNS PVC
* Add CNS PVC to deployment (can be done via GUI, not this will trigger a re-deploy) 
* OC RSH to POD with both PV types (CSR and CNS)
* Copy data (use cp or tar, don't forget the -p option to preserve dates, ownership, etc) 
* Change the deploy-config (edit yaml) to connect to CNS PV only
* Verify 
* Delete CRS PVC

What are the quotas for CNS PV?
* Gluster-File: 10pv and 200Gi
* Gluster-Block: 5pv and 200Gi
