---
title: Upgrade Grafana in TidbMonitor
summary: Learn how to upgrade the Grafana version used by TidbMonitor, including in environments without internet access, and how to roll back.
---

# Upgrade Grafana in TidbMonitor

This document describes how to upgrade the Grafana container deployed by [TidbMonitor](monitor-a-tidb-cluster.md) to a newer version, for example from Grafana 7.5.x to Grafana 12.4.x. The commands in this document use Grafana 12.4.0 as an example. Replace it with the 12.4.x patch version that you use. It also describes how to perform the upgrade in a Kubernetes cluster that cannot access the internet, and how to roll back.

Upgrading Grafana restarts only the TidbMonitor Pod. PD, TiKV, TiDB, and other TiDB cluster components are not restarted, and the Prometheus configuration is not changed. While the TidbMonitor Pod is stopped or restarting, Prometheus does not collect monitoring data, so expect a short gap in metrics.

> **Warning:**
>
> - The TidbMonitor examples in this documentation use Grafana 7.5.11. Before you upgrade Grafana in production, verify the target version in a test environment that matches your production environment.
> - Grafana migrates its database during the first startup of a newer version. Grafana does not support downgrading a migrated database. To roll back, you must restore the database backup that you create in [Step 2](#step-2-back-up-grafana).

## Prerequisites

- TidbMonitor is deployed as described in [Deploy Monitoring and Alerts for a TiDB Cluster](monitor-a-tidb-cluster.md).
- Persistent storage is enabled for TidbMonitor (`spec.persistent: true`). If persistent storage is disabled, Grafana data is lost when the Pod restarts.
- TidbMonitor does not use shards (`spec.shards` is not set or is `1`). This document does not cover sharded TidbMonitor objects, in which each shard Pod has its own Grafana database.
- You have permission to edit the TidbMonitor object, and to create and delete Pods in the TidbMonitor namespace.

In this document, `${namespace}` is the namespace of the TidbMonitor, and `${monitor_name}` is the name of the TidbMonitor. To list all TidbMonitor objects, run the following command:

{{< copyable "shell-regular" >}}

```shell
kubectl get tidbmonitor -A
```

## Step 1: Prepare the Grafana image

If the Kubernetes cluster can access Docker Hub, skip this step.

If the Kubernetes cluster cannot access the internet, prepare the image on a machine that has internet access and then move it into the cluster's network:

1. Check the CPU architecture of your Kubernetes nodes:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl get nodes -L kubernetes.io/arch
    ```

2. Pull the target Grafana image for that architecture and save it to a file. Set `${arch}` to `amd64` or `arm64` according to the output of the previous step. If your cluster has nodes of both architectures, either repeat this step for each architecture or schedule TidbMonitor only on nodes of one architecture.

    {{< copyable "shell-regular" >}}

    ```shell
    docker pull --platform linux/${arch} grafana/grafana:12.4.0
    docker save -o grafana-12.4.0-${arch}.tar grafana/grafana:12.4.0
    sha256sum grafana-12.4.0-${arch}.tar > grafana-12.4.0-${arch}.tar.sha256
    ```

3. Transfer the `.tar` file and its `.sha256` file to a machine in the cluster's network, and verify the file:

    {{< copyable "shell-regular" >}}

    ```shell
    sha256sum -c grafana-12.4.0-${arch}.tar.sha256
    ```

4. Load the image and push it to your private image registry. Replace `${registry}` with the address of your registry:

    {{< copyable "shell-regular" >}}

    ```shell
    docker load -i grafana-12.4.0-${arch}.tar
    docker tag grafana/grafana:12.4.0 ${registry}/grafana/grafana:12.4.0
    docker push ${registry}/grafana/grafana:12.4.0
    ```

    If you do not use a private registry, load the image on every Kubernetes node that can run the TidbMonitor Pod instead. For example, on nodes that use containerd, run `ctr -n k8s.io images import grafana-12.4.0-${arch}.tar`. In this case, the image pull policy must be `IfNotPresent`:

    - Keep `spec.imagePullPolicy` set to `IfNotPresent`.
    - If `spec.grafana.imagePullPolicy` is set, it overrides `spec.imagePullPolicy` for Grafana. Set it to `IfNotPresent` as well.

## Step 2: Back up Grafana

To get a consistent copy of the Grafana database, stop the TidbMonitor Pod and copy the database from its PersistentVolumeClaim (PVC) while Grafana is not running.

1. Save the current TidbMonitor definition for reference. You need the current Grafana `version` and `baseImage` values if you roll back:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl get tidbmonitor ${monitor_name} -n ${namespace} -o yaml > tidbmonitor-backup.yaml
    ```

2. Get the name of the PVC used by the TidbMonitor Pod, and record it as `${pvc_name}`:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl get pod ${monitor_name}-monitor-0 -n ${namespace} -o jsonpath='{range .spec.volumes[*]}{.persistentVolumeClaim.claimName}{"\n"}{end}'
    ```

3. Stop the TidbMonitor Pod by setting `spec.replicas` to `0`, and wait until the Pod is deleted:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl patch tidbmonitor ${monitor_name} -n ${namespace} --type merge -p '{"spec":{"replicas":0}}'
    kubectl wait --for=delete pod/${monitor_name}-monitor-0 -n ${namespace} --timeout=300s
    ```

4. Create a temporary Pod that mounts the PVC. Save the following manifest as `grafana-data-helper.yaml`, replacing `${namespace}` and `${pvc_name}`. If the PVC uses local storage, add a `nodeSelector` so that the Pod runs on the node that holds the volume.

    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: grafana-data-helper
      namespace: ${namespace}
    spec:
      containers:
      - name: helper
        image: busybox:1.36
        command: ["sleep", "infinity"]
        volumeMounts:
        - name: data
          mountPath: /data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: ${pvc_name}
    ```

    In an environment without internet access, push the `busybox` image to your private registry and update `image` accordingly.

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl apply -f grafana-data-helper.yaml
    kubectl wait --for=condition=Ready pod/grafana-data-helper -n ${namespace} --timeout=300s
    ```

5. Find the Grafana database in the volume, and record its path as `${grafana_db_path}`:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl exec -n ${namespace} grafana-data-helper -- find /data -name grafana.db
    ```

6. Copy the database out of the volume:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl cp ${namespace}/grafana-data-helper:${grafana_db_path} ./grafana-backup.db
    ```

7. Delete the temporary Pod, and start the TidbMonitor Pod again by setting `spec.replicas` back to `1`:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl delete pod grafana-data-helper -n ${namespace}
    kubectl patch tidbmonitor ${monitor_name} -n ${namespace} --type merge -p '{"spec":{"replicas":1}}'
    ```

8. Optional: if your storage supports [volume snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/), you can also take a snapshot of the PVC while the TidbMonitor Pod is stopped in step 3.

9. Optional: export custom dashboards as JSON files in the Grafana UI. The built-in TiDB dashboards do not need to be exported because the `tidb-monitor-initializer` container recreates them each time the Pod starts.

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

    The output must contain `"database": "ok"` and the target version. After a [rollback](#roll-back-grafana), the output must contain the previous version instead.

3. In the Grafana UI, verify the following:

    - You can log in with existing accounts.
    - The Prometheus data source exists, and the data source test succeeds.
    - All TiDB dashboards are listed, and the main dashboards, such as Overview, TiDB, PD, and TiKV-Details, show data.
    - No panels show errors such as "panel plugin not found". Grafana 12 does not support AngularJS panels and automatically migrates legacy Graph panels to Time series panels.
    - Custom dashboards, folders, and alert rules are preserved.

4. Verify that Prometheus still scrapes all components. Run `kubectl port-forward -n ${namespace} svc/${monitor_name}-prometheus 9090:9090`, open <http://localhost:9090/targets>, and confirm that all PD, TiKV, and TiDB targets are `UP`.

## Roll back Grafana

If the upgrade fails, restore the database backup while Grafana is stopped, and then start the previous Grafana version:

1. Stop the TidbMonitor Pod:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl patch tidbmonitor ${monitor_name} -n ${namespace} --type merge -p '{"spec":{"replicas":0}}'
    kubectl wait --for=delete pod/${monitor_name}-monitor-0 -n ${namespace} --timeout=300s
    ```

2. Create the temporary Pod from `grafana-data-helper.yaml` as described in [Step 2](#step-2-back-up-grafana):

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl apply -f grafana-data-helper.yaml
    kubectl wait --for=condition=Ready pod/grafana-data-helper -n ${namespace} --timeout=300s
    ```

3. Copy the backup database into the volume, replacing the migrated database:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl cp ./grafana-backup.db ${namespace}/grafana-data-helper:${grafana_db_path}
    ```

4. Restore the file ownership. `kubectl cp` keeps the user ID from the machine where you run the command, but Grafana must be able to write to the database.

    1. List the files in the Grafana data directory with numeric owners. Replace `${grafana_data_dir}` with the directory that contains `grafana.db`, for example `/data/grafana`:

        {{< copyable "shell-regular" >}}

        ```shell
        kubectl exec -n ${namespace} grafana-data-helper -- ls -ln ${grafana_data_dir}
        ```

    2. Set the owner of `grafana.db` to the user ID and group ID of the other files in the directory, and restrict its permissions to `640`, which Grafana expects. By default, Grafana runs as user ID `472`:

        {{< copyable "shell-regular" >}}

        ```shell
        kubectl exec -n ${namespace} grafana-data-helper -- chown ${uid}:${gid} ${grafana_db_path}
        kubectl exec -n ${namespace} grafana-data-helper -- chmod 640 ${grafana_db_path}
        ```

5. Delete the temporary Pod:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl delete pod grafana-data-helper -n ${namespace}
    ```

6. Edit the TidbMonitor. Set `spec.grafana.version` and `spec.grafana.baseImage` back to the values in `tidbmonitor-backup.yaml`, remove any `spec.grafana.envs` entries that you added in Step 3, and set `spec.replicas` to `1`:

    {{< copyable "shell-regular" >}}

    ```shell
    kubectl edit tidbmonitor ${monitor_name} -n ${namespace}
    ```

7. Verify Grafana as described in [Step 4](#step-4-verify-the-upgrade). The health check must report the previous Grafana version.
