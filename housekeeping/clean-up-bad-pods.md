**Contents**
- [1. Bad pod with `Deployment` as parent](#1-bad-pod-with-deployment-as-parent)
- [2. Bad pod with `Job` as parent](#2-bad-pod-with-job-as-parent)
- [3. Bad pod with no parent object i.e. `sp-` pods](#3-bad-pod-with-no-parent-object-ie-sp--pods)

## 1. Bad pod with `Deployment` as parent

Get problematic pods and their deployment name.

```bash
k get po --field-selector=status.phase!=Running,status.phase!=Succeeded -L release
```

If a pod keeps on restarting and failing due to `ImagePullErr` or other, and if the deployment has no healthy pods running, scale the deployment down to 0 replicas.

```bash
k scale deploy <deploy name> --replicas=0
```

If the deployment has 1 healthy pod running, delete the unhealthy pod.

```bash
k delete po <bad pod>
```

## 2. Bad pod with `Job` as parent

Note that the jobs can be a pre-hook or a post-hook job. Get the pod's owner.

```Bash
kubectl get po <bad pod> -o jsonpath='{.metadata.ownerReferences}'
#[{"apiVersion":"batch/v1","blockOwnerDeletion":true,"controller":true,"kind":"Job","name":"delete-user-job","uid":"3f18-4593-b7cd-49daa365"}]% 
```

This pod will probably have an `ImagePullBackOff` status because it is using a Bitnami image that no longer exists. Or there could be another reason the pod is failing.

```Bash
kubectl describe po <bad pod>
#Events:
#  Type     Reason   Age                     From     Message
#  ----     ------   ----                    ----     -------
#  Normal   BackOff  54s (x121167 over 19d)  kubelet  Back-off pulling image "bitnami/kubectl:1.28"
#  Warning  Failed   54s (x121167 over 19d)  kubelet  Error: ImagePullBackOff
```

If the job has been unsuccessfully running for many days, delete it.

```Bash
kubectl delete job <bad pod>
```

## 3. Bad pod with no parent object i.e. `sp-` pods

`sp-` pods are a common example of orphaned ShinyProxy pods and are created when a user tries to access a ShinyProxy app. Get the deployment name.

```bash
k get po --field-selector=status.phase!=Running,status.phase!=Succeeded \
  -L shinyproxy-app,openanalytics.eu/sp-instance
```

For the Shiny apps that do not starts successfully when requesting their URL, could be due to config issues, scale down the replicas to 0.

```bash
k scale deploy <deploy name> --replicas=0
```

Clean up the orphaned sp- pods.

```bash
k get po -l shinyproxy-app=<deploy name>
k delete po -l shinyproxy-app=<deploy name>
```
