Sometimes we see some apps that are in an unhealthy state from the Grafana dashboard. The dashboard contains a link to the API endpoint output with a list of the app names. For example:

```
apps_not_running	
0	"bad app 1"
1	"bad app 2"
2	"bad app 3"
```

To troubleshoot those apps, we need to get information about their name, ID, deployment, project, etc.

> [!IMPORTANT]  
> App names shown in the API call are truncated. When querying for those apps, you will get several matches.

To get the app data, you can:

1. Exec into the studio pod and open a Django shell:

```Bash
kubectl exec studio-pod -it -- bash
python manage.py shell
```

2. Perform this query:

```Python
from apps.models import BaseAppInstance

instance_names = ["bad app 1", "bad app 2", "bad app 3"]

for n in instance_names:
    rows = (
        BaseAppInstance.objects
        .filter(name__icontains=n)
        .select_related("app", "project", "subdomain", "owner")
        .values("id", "name", "app__name", "project__name", "subdomain__subdomain", "owner__email")
    )
    for r in rows:
        print(
            f"id={r['id']} "
            f"name={r['name']} "
            f"app={r['app__name']} "
            f"project={r['project__name']} "
            f"deployment={r['subdomain__subdomain']} "
            f"owner={r['owner__email']}"
        )
```

3. For every problematic app name, use the output from the above query to discern which a app is unhealthy. You can do that by looking for the deployment in Rancher and looking for the project from Serve's projects panel while logged in as the admin user.

> [!IMPORTANT]  
> It is important that when you have located an app with an unhealthy status from Serve's UI in the project view, that you open the app link before doing anything because sometimes the app status is unhealthy but the app link opens successfully.

Some measures you can take include:

* Scaling down the problematic app deployment to 0 from Rancher and waiting a few days to see if the user gets in touch
* When making sure that the app is unhealthy and not in use, delete the app from Serve's interface from the project view
