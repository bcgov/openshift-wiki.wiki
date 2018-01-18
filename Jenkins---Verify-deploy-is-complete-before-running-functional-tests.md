Issue:

Need to verify if deployment completed before running functional test


Solution:

Add line to Jenkinsfile:

            openshiftVerifyDeployment depCfg: '[dev-deploy-config]', namespace: '[dev-namespace]', replicaCount: 1, verbose: 'false', verifyReplicaCount: 'false'

Example:

            openshiftVerifyDeployment depCfg: 'platform-dev', namespace: 'devex-platform-dev', replicaCount: 1, verbose: 'false', verifyReplicaCount: 'false'

Grant access for Jenkins to dev env:

oc policy add-role-to-user view -z system:serviceaccount:[tools-namespace]:jenkins -n [dev-namespace]

Example:

oc policy add-role-to-user view -z system:serviceaccount:devex-platform-tools:jenkins -n devex-platform-dev 

Note:  

openshiftVerifyDeployment doesn't really work well with Rolling deployment strategy when verify the replica count.
This is because rolling always has pod running, it only shutdown the old pods when new ones available. openshiftVerifyDeployment returns immediately for rolling deployment. It does work as expected for recreate strategy.

