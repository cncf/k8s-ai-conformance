# Dynamic Resource Allocation (DRA) on CKP 1.35.6

Requirement: `dra_support`. The platform must support the DRA APIs.

CKP 1.35.6 serves the stable DRA API, `resource.k8s.io/v1`. It is on by default, so no feature gate or extra setting is needed.

## Evidence

This output is from the cluster used for this submission (server version `v1.35.6-ckp`):

```console
$ kubectl api-resources --api-group=resource.k8s.io -o wide
NAME                     SHORTNAMES   APIVERSION           NAMESPACED   KIND                    VERBS                                                        CATEGORIES
deviceclasses                         resource.k8s.io/v1   false        DeviceClass             create,delete,deletecollection,get,list,patch,update,watch
resourceclaims                        resource.k8s.io/v1   true         ResourceClaim           create,delete,deletecollection,get,list,patch,update,watch
resourceclaimtemplates                resource.k8s.io/v1   true         ResourceClaimTemplate   create,delete,deletecollection,get,list,patch,update,watch
resourceslices                        resource.k8s.io/v1   false        ResourceSlice           create,delete,deletecollection,get,list,patch,update,watch
```

All four DRA resource types are served: `DeviceClass`, `ResourceClaim`, `ResourceClaimTemplate` and `ResourceSlice`.

## Check it on your cluster

```bash
kubectl get --raw /apis/resource.k8s.io/v1
kubectl api-resources --api-group=resource.k8s.io -o wide
```

## Scope

The DRA API is part of CKP. A DRA driver comes from the device vendor and is installed separately. By default, the CKP `nvidia-gpu` add-on offers GPUs through the NVIDIA device plugin, and the tests in this submission used that mode. We did not install a DRA driver for this run.

See the [Kubernetes DRA documentation](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/) for how to use the API.
