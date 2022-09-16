Without creating this `ClusterRole` it was not possible to create application in ArgoCD:

```
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: argo
subjects:
  - kind: ServiceAccount
    name: openshift-gitops-argocd-application-controller
    namespace: openshift-gitops
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: admin
```

* Multiple applications in the same namespace didn't work. Refer: https://github.com/argoproj/argo-cd/issues/3913
  For now, we deployed services and apps through the same helm chart
* The application is exposing 3000 as the port. But the configuration expects 8080
* We are not able to get the details of the binding (We tried to forward 3000, but that didn't work).
* After deleting a Deployment, select "prune" option during sync (Otherwise object is not getting deleted)
------------

How does the route for webhook created? Is that generated through EventListener trigger?
