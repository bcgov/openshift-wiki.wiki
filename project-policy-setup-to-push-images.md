
oc project <apps-test>

oc policy add-role-to-user system:image-puller system:serviceaccount:<apps-test>:default -n <apps-tools>

oc process -f OpenShift/Templates/<apps>-deployment-template.json -p APP_DEPLOYMENT_TAG=test | oc create -f -

oc policy add-role-to-user edit system:serviceaccount:<apps-tools>:default -n M<apps-test>
