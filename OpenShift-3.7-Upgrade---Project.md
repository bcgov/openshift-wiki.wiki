
{
  "kind": "HorizontalPodAutoscaler",
  "apiVersion": "extensions/v1beta1",
  "metadata": {
    "name": "${NAME}",
    "labels": {
      "app": "${NAME}"
    }
  },
  "spec": {
    "scaleRef": {
      "kind": "DeploymentConfig",
      "name": "${NAME}",
      "apiVersion": "extensions/v1beta1",
      "subresource": "scale"
    },
    "minReplicas": 2,
    "maxReplicas": 6
  }
}


{
  "kind": "HorizontalPodAutoscaler",
  "apiVersion": "autoscaling/v1",
  "metadata": {
    "name": "${NAME}",
    "labels": {
      "app": "${NAME}"
    }
  },
  "spec": {
    "scaleTargetRef": {
      "kind": "DeploymentConfig",
      "name": "${NAME}"
    },
    "minReplicas": 2,
    "maxReplicas": 6
  }
}
 