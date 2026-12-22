**Contents**
- [Realtime view using `kubectl top`](#realtime-view-using-kubectl-top)
- [Realtime view using `k9s`](#realtime-view-using-k9s)

## Realtime view using `kubectl top`

```Bash
# Watch pods
watch kubectl top pods

# Watch containers within pods
watch kubectl top pods --containers

# Watch a targeted pod
watch kubectl top -n serve-dev pods -l app=studio-app --containers
```

## Realtime view using `k9s`

[k9s](https://k9scli.io/) is a tool used to interact with a cluster from the command-line. It provides more information than `kubectl top`.

1. Install k9s on Mac:

```Bash
# Install k9s
brew install derailed/k9s/k9s
```

2. Start a session:

```Bash
k9s -n serve-dev
```

3. Narrow down your view to a specific pod. With the session open, type: `/app=studio-app` and press enter.

4. View a pod description by navigating to the pod and pressing `d`.

5. Press `y` to view the pod's YAML. For example to check the Celery pod memory usage, look for `resources.limits.memory`. Memory usage is high but within limits.

6. View a pod's log by pressing `l`.
