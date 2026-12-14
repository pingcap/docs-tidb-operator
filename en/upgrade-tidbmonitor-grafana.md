---
title: Upgrade Grafana in TidbMonitor
summary: Learn how to upgrade the Grafana version used by TidbMonitor, including in environments without internet access, and how to roll back.
---

# Upgrade Grafana in TidbMonitor

This document describes how to upgrade the Grafana container deployed by [TidbMonitor](monitor-a-tidb-cluster.md) to a newer version, for example from Grafana 7.5.x to Grafana 12.4.x. The commands in this document use Grafana 12.4.0 as an example. Replace it with the 12.4.x patch version that you use. It also describes how to perform the upgrade in a Kubernetes cluster that cannot access the internet, and how to roll back.

Upgrading Grafana restarts only the TidbMonitor Pod. PD, TiKV, TiDB, and other TiDB cluster components are not restarted, and the Prometheus configuration is not changed.

> **Warning:**
>
> - The TidbMonitor examples in this documentation use Grafana 7.5.11. Before you upgrade Grafana in production, verify the target version in a test environment that matches your production environment.
> - Grafana migrates its database during the first startup of a newer version. Grafana does not support downgrading a migrated database. To roll back, you must restore the database backup that you create in [Step 2](#step-2-back-up-grafana).

## Prerequisites

- TidbMonitor is deployed as described in [Deploy Monitoring and Alerts for a TiDB Cluster](monitor-a-tidb-cluster.md).
- Persistent storage is enabled for TidbMonitor (`spec.persistent: true`). If persistent storage is disabled, Grafana data is lost when the Pod restarts.
- You have permission to edit the TidbMonitor object and to run `kubectl exec` and `kubectl cp` against the TidbMonitor Pod.

In this document, `${namespace}` is the namespace of the TidbMonitor, and `${monitor_name}` is the name of the TidbMonitor. To list all TidbMonitor objects, run the following command:

{{< copyable "shell-regular" >}}

```shell
kubectl get tidbmonitor -A
```

## Step 1: Prepare the Grafana image

If the Kubernetes cluster can access Docker Hub, skip this step.

If the Kubernetes cluster cannot access the internet, prepare the image on a machine that has internet access and then move it into the cluster's network:

1. Pull the target Grafana image for the CPU architecture of your Kubernetes nodes, and save it to a file:

    {{< copyable "shell-regular" >}}

    ```shell
    docker pull --platform linux/amd64 grafana/grafana:12.4.0
    docker save -o grafana-12.4.0.tar grafana/grafana:12.4.0
    sha256sum grafana-12.4.0.tar > grafana-12.4.0.tar.sha256
    ```

2. Transfer `grafana-12.4.0.tar` and `grafana-12.4.0.tar.sha256` to a machine in the cluster's network, and verify the file:

    {{< copyable "shell-regular" >}}

    ```shell
    sha256sum -c grafana-12.4.0.tar.sha256
    ```

3. Load the image and push it to your private image registry. Replace `${registry}` with the address of your registry:

    {{< copyable "shell-regular" >}}

    ```shell
    docker load -i grafana-12.4.0.tar
    docker tag grafana/grafana:12.4.0 ${registry}/grafana/grafana:12.4.0
    docker push ${registry}/grafana/grafana:12.4.0
    ```

    If you do not use a private registry, load the image on every Kubernetes node that can run the TidbMonitor Pod instead. For example, on nodes that use containerd, run `ctr -n k8s.io images import grafana-12.4.0.tar`. In this case, keep `spec.imagePullPolicy` set to `IfNotPresent`.

## Step 2: Back up Grafana

1. Save the current TidbMonitor definition:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl get tidbmonitor ${monitor_name} -n ${namespace} -o yaml > tidbmonitor-backup.yaml
    ```

2. Get the Grafana data directory in the TidbMonitor Pod:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl exec -n ${namespace} ${monitor_name}-monitor-0 -c grafana -- env | grep GF_PATHS_DATA
    ```

3. Copy the Grafana database out of the Pod. Replace `${grafana_data_path}` with the directory returned in the previous step:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl cp -c grafana ${namespace}/${monitor_name}-monitor-0:${grafana_data_path}/grafana.db ./grafana-backup.db
    ```

4. Optional: export custom dashboards as JSON files in the Grafana UI. The built-in TiDB dashboards do not need to be exported because the `tidb-monitor-initializer` container recreates them each time the Pod starts.

## Step 3: Upgrade Grafana

1. Edit the TidbMonitor:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl edit tidbmonitor ${monitor_name} -n ${namespace}
    ```

2. Update `spec.grafana.version`. If you use a private registry, also update `spec.grafana.baseImage`. Keep the other existing fields unchanged:

    ```yaml
    spec:
      grafana:
        baseImage: ${registry}/grafana/grafana
        version: 12.4.0
    ```

    If the cluster cannot access the internet, you can also disable Grafana's update checks, usage reporting, and news feed by setting environment variables in `spec.grafana.envs`:

    ```yaml
    spec:
      grafana:
        envs:
          GF_ANALYTICS_REPORTING_ENABLED: "false"
          GF_ANALYTICS_CHECK_FOR_UPDATES: "false"
          GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES: "false"
          GF_NEWS_NEWS_FEED_ENABLED: "false"
    ```

3. Save the change and wait for the TidbMonitor Pod to restart and become ready:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl get pods -n ${namespace} -w
    ```

4. Check the Grafana log for database migration errors. The first startup might take several minutes while Grafana migrates its database. Do not restart the Pod during the migration.

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl logs -n ${namespace} ${monitor_name}-monitor-0 -c grafana | grep -iE "migrat|error"
    ```

## Step 4: Verify the upgrade

1. Access Grafana through port forwarding:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl port-forward -n ${namespace} svc/${monitor_name}-grafana 3000:3000
    ```

    If Grafana is exposed through `NodePort`, `LoadBalancer`, or Ingress, you can use that address instead of port forwarding, and replace `http://localhost:3000` in the following steps with that address.

2. Check the Grafana version and database status:

    {{< copyable "shell-regular" >}}

    ```shell
    curl -s http://localhost:3000/api/health
    ```

    The output must contain `"database": "ok"` and the target version.

3. In the Grafana UI, verify the following:

    - You can log in with existing accounts.
    - The Prometheus data source exists, and the data source test succeeds.
    - All TiDB dashboards are listed, and the main dashboards, such as Overview, TiDB, PD, and TiKV-Details, show data.
    - No panels show errors such as "panel plugin not found". Grafana 12 does not support AngularJS panels and automatically migrates legacy Graph panels to Time series panels.
    - Custom dashboards, folders, and alert rules are preserved.

4. Verify that Prometheus still scrapes all components. Run `kubectl port-forward -n ${namespace} svc/${monitor_name}-prometheus 9090:9090`, open <http://localhost:9090/targets>, and confirm that all PD, TiKV, and TiDB targets are `UP`.

## Roll back Grafana

If the upgrade fails, roll back to the previous Grafana version and restore the database backup:

1. Restore the previous TidbMonitor definition:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl apply -f tidbmonitor-backup.yaml
    ```

2. After the Pod starts, copy the backup database into the Grafana container:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl cp -c grafana ./grafana-backup.db ${namespace}/${monitor_name}-monitor-0:${grafana_data_path}/grafana.db
    ```

3. Restart the Pod so that Grafana loads the restored database:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl delete pod -n ${namespace} ${monitor_name}-monitor-0
    ```

4. Verify Grafana as described in [Step 4](#step-4-verify-the-upgrade).

If the previous Grafana version cannot start on the migrated database, mount the TidbMonitor PersistentVolumeClaim in a temporary Pod and copy the backup database into the Grafana data directory.
