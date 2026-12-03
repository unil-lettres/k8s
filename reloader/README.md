# Reloader

[Stakater Reloader](https://github.com/stakater/Reloader) restarts workloads (rolling update) when a Secret or ConfigMap they use changes.

## Opt in

Reloader does nothing for a workload without an annotation. Put it on the Deployment, StatefulSet or DaemonSet, not on the Secret or ConfigMap.

```yaml
metadata:
  annotations:
    # Target any Secret/ConfigMap the pod references
    reloader.stakater.com/auto: "true"
    # or only specific objects:
    # secret.reloader.stakater.com/reload: "vmui-auth"
    # configmap.reloader.stakater.com/reload: "app-config"
```
