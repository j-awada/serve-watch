0. List Helm releases that are stuck uninstalling

```Bash
helm list --uninstalling                                                                                                        
# NAME    NAMESPACE       REVISION        UPDATED STATUS  CHART   APP VERSION
# bad-helm-release-1
# bad-helm-release-2
```

1. Check if the releases have any resources

```Bash
for R in bad-helm-release-1 bad-helm-release-2; do
  kubectl get all,job -l "app.kubernetes.io/instance=$R"
  echo
done
# No resources found in namespace.
```

2. Check if the releases have any lingering secrets

```Bash
for R in bad-helm-release-1 bad-helm-release-2; do
  kubectl get secret -l "name=$R,owner=helm"
  echo
done
# sh.helm.release.v1.bad-helm-release-1.v1   helm.sh/release.v1   1      370d
# sh.helm.release.v1.bad-helm-release-2.v1   helm.sh/release.v1   1      370d
```

3. Remove the secrets so that the release completes the uninstallation

```Bash
for R in bad-helm-release-1 bad-helm-release-2; do
  kubectl delete secret -l "name=$R,owner=helm"
done
```
