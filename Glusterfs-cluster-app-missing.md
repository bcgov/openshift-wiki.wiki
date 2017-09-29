Issue:

Container does not start. Events show errors binding to persistent storage. Glusterfs serice and endpoint do net exist.

Solution:

While in your project re-create glusterfs-cluster-app service and endpoint from yaml file with oc create -f <yaml>
Yaml files for endpoint and service are at
* https://github.com/BCDevOps/openshift-tools/blob/master/resources/glusterfs-cluster-app-endpoints.yml
* https://github.com/BCDevOps/openshift-tools/blob/master/resources/glusterfs-cluster-app-service.yml

Verify:

* oc get endpoints
* oc get svc

Both should show a glusterfs-cluster-app entry. 


