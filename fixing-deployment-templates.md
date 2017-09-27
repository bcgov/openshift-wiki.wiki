
7  OpenShift/Templates/land-designations-deployment-template.json
 @@ -70,7 +70,8 @@
  						],
  						"from": {
  							"kind": "ImageStreamTag",
 -							"name": "${NAME}:${APP_DEPLOYMENT_TAG}"
 +							"namespace": "${APP_IMAGE_NAMESPACE}",
 +							"name": "${APP_IMAGE_NAME}:${APP_DEPLOYMENT_TAG}"
  						}
  					}
  				},
 @@ -218,7 +219,7 @@
  			"name": "APP_IMAGE_NAME",
  			"displayName": "Application image name.",
  			"description": "Application image name.",
 -			"value": "moe-land-designations",
 +			"value": "rshiny",
  			"required": true
  		},{
  			"name": "DOMAIN",
 @@ -229,7 +230,7 @@
  			"name": "APP_IMAGE_NAMESPACE",
  			"displayName": "Namespace containing application images.",
  			"description": "Namespace containing application images.",
 -			"value": "moe-land-designations",
 +			"value": "moe-land-designations-tools",
  			"required": true
  		},{
  			"name": "APP_DEPLOYMENT_TAG",






OpenShift/Templates/land-designations-deployment-template.json
 @@ -70,7 +70,8 @@
  						],
  						"from": {
  							"kind": "ImageStreamTag",
 -							"name": "${NAME}:${APP_DEPLOYMENT_TAG}"
 +							"namespace": "${APP_IMAGE_NAMESPACE}",
 +							"name": "${APP_IMAGE_NAME}:${APP_DEPLOYMENT_TAG}"
  						}
  					}
  				},
 @@ -218,7 +219,7 @@
  			"name": "APP_IMAGE_NAME",
  			"displayName": "Application image name.",
  			"description": "Application image name.",
 -			"value": "moe-land-designations",
 +			"value": "rshiny",
  			"required": true
  		},{
  			"name": "DOMAIN",
 @@ -229,7 +230,7 @@
  			"name": "APP_IMAGE_NAMESPACE",
  			"displayName": "Namespace containing application images.",
  			"description": "Namespace containing application images.",
 -			"value": "moe-land-designations",
 +			"value": "moe-land-designations-tools",
  			"required": true
  		},{
  			"name": "APP_DEPLOYMENT_TAG",


oc project moe-land-designations-test
oc policy add-role-to-user system:image-puller system:serviceaccount:moe-land-designations-test:default -n moe-land-designations-tools

oc process -f OpenShift/Templates/land-designations-deployment-template.json -p APP_DEPLOYMENT_TAG=test | oc create -f -



oc process -f OpenShift/Templates/land-designations-deployment-template.json -p APP_DEPLOYMENT_TAG=test | oc create -f -


oc create imagestream rshiny-moe-land-designations -n moe-land-designations-tools